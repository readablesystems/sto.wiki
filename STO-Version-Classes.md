Concurrency Control (CC) in STO is implemented by individual "version" classes. We use the term "version" here to note the optimistic origin of STO's system architecture. The current STO architecture is no longer restricted to OCC only, but the term "version" is preserved. A STO "version" may actually be a lock, in case of pessimistic CC, or a more complex combination of timestamps as in the case of TicToc.

All STO versions adhere to the same interface so that a data type doesn't have to create separate implementations for different CCs. It also makes it possible for STO to use a unified commit protocol for all CC mechanisms. To minimize run-time overhead of such an interface, this interface is enforced at compile time through the use of a C++ [Curiously Recurring Template Pattern (CRTP)](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern). The interface is defined in `sto-core/VersionBase.hh`.

## Native Representation

All STO versions are implemented using 64-bit words. We assume 64-bit hardware so accesses to individual STO versions should be atomic (except for uncompressed TicToc, where there are two 64-bit words per version). These 64-bit words used as versions all have the following common layout, as defined by `class TransactionTid` in `sto-core/VersionBase.hh`:
```text
|------VALUE-----|O|D|U|N|L|--MASK--|
      52 bits     1 1 1 1 1  7 bits
```
Explanations (in the context of OCC):
- `MASK`: Stores the id of the thread holding a lock on the version. 7 bits for the `MASK` field means that we can support up to 128 threads in the same system.
- `L`: The exclusive lock bit. Threads compare-and-swap (CAS) on this bit to synchronize write accesses.
- `N`: The "non-opaque" bit. Used only if opacity is enabled, and forces a full read set validation when it is observed.
- `U`: User-defined bit. This bit is usually used to mark eagerly inserted items of a transaction (to make other transactions aware that it is uncommitted and ignore its existence).
- `D`: Dirty bit. Like the lock bit, but it also tells the reader it is not safe to access the underlying object because an update is actively taking place.
- `O`: Optimistic bit. This is the bit used by adaptive reader-writer lock to signal that the lock is in optimistic mode.
- `VALUE`: This is where value of a version is stored. When we say OCC "increments" a version, this is the value we actually increment (before unlocking).

### Special Layout for Compressed TicToc Versions

Compressed TicToc versions have a more specialized layout that's backwards compatible with the aforementioned common layout:
```text
|-----WTS value-----|--delta--|--TTid bits--|
       44 bits        8 bits      12 bits
```
The `TTid bits` are reserved to have the same meanings as they do in the common layout. The 44-bit `WTS value` stores the write timestamp, and `delta` stores how far ahead the read timestamp is from the write timestamp.

## STO Version Interface

`class VersionBase` defines the public interface of STO version classes:

```cpp
template <typename VersImpl>
class VersionBase {
public:
    typedef TransactionTid::type type;

    VersionBase() : v_(initialized_tid) {}
    explicit VersionBase(type v) : v_(v) {}

    type value() const {
        return v_;
    }
    volatile type& value() {
        return v_;
    }

    // Interface exposed to STO the commit protocol (cp)
    // Logical try-lock/unlock at commit time
    bool cp_try_lock(TransItem& item, int thread_id) {
        return impl().cp_try_lock_impl(item, thread_id);
    }
    void cp_unlock(TransItem& item) {
        impl().cp_unlock_impl(item);
    }

    // access/compute commit tid (used by GV/TicToc)
    static type& cp_access_tid(Transaction& txn) {
        return VersImpl::cp_access_tid_impl(txn);
    }
    type cp_commit_tid(Transaction& txn) {
        return impl().cp_commit_tid_impl(txn);
    }

    // Logical updates to transaction version number/timestamps
    void cp_set_version_unlock(type new_v) {
        impl().cp_set_version_unlock_impl(new_v);
    }
    void cp_set_version(type new_v) {
        impl().cp_set_version_impl(new_v);
    }

    bool cp_check_version(Transaction& txn, TransItem& item) {
        return impl().cp_check_version_impl(txn, item);
    }

    // Interface exposed to STO runtime tracking set management (TItem)
    bool acquire_write(TransItem& item) {
        return impl().acquire_write_impl(item);
    }
    template <typename T>
    bool acquire_write(TransItem& item, const T& wdata) {
        return impl().acquire_write_impl(item, wdata);
    }
    template <typename T>
    bool acquire_write(TransItem& item, T&& wdata) {
        return impl().acquire_write_impl(item, wdata);
    }
    template <typename T, typename... Args>
    bool acquire_write(TransItem& item, Args&&... args) {
        return impl().acquire_write_impl(item, std::forward<Args>(args)...);
    }

    bool observe_read(TransItem& item) {
        return observe_read(item, true);
    }
    bool observe_read(TransItem& item, bool add_read) {
        return impl().observe_read_impl(item, add_read);
    }

    // Optional interface exposed to data types so that things like bucket/node
    // version are easier to handle
    void inc_nonopaque() {
        impl().inc_nonopaque_impl();
    }
    void lock_exclusive() {
        impl().lock_exclusive_impl();
    }
    void unlock_exclusive() {
        impl().unlock_exclusive_impl();
    }
    type unlocked_value() const {
        return impl().unlocked_value_impl();
    }

protected:
    type v_;

    VersImpl& impl() {
        return static_cast<VersImpl&>(*this);
    }
    const VersImpl& impl() const {
        return static_cast<const VersImpl&>(*this);
    }
};
```

All methods whose names begin with `cp_` are used during the commit protocol only. It usually means they are used in the `TObject` interface methods. Note the `observe_read()` and `acquire_write()` methods, which correspond to (and not to be confused with) `TransItem::observe()` and `TransItem::acquire_write()` methods. These methods are called by `TransItem` methods internally and are usually not used directly by data types. Data types simply declare the version class to use and pass version objects along through the `TransItem` interface.

## Available CC Mechanisms

STO currently support the following CC mechanisms, each implemented by a separate version class:

1. **OCC**, implemented by classes `TVersion` or `TNonopaqueVersion` in `sto-core/OCCVersions.hh`, depending on whether opacity is needed.
2. **2PL** (reader-writer lock), implemented by class `TLockVersion<false>` (template parameter indicates whether locking is adaptive) in `sto-core/EagerVersions.hh`.
3. **Adaptive reader-writer lock**, implemented by class `TLockVersion<true>` in `sto-core/EagerVersions.hh`.
4. **SwissTM-style CC** [1] (with contention manager and eager writer locking), implemented by class `TSwissVersion` in `sto-core/EagerVersions.hh`.
5. **TicToc** [2], implemented by `TicTocVersion` or `TicTocCompressedVersion` in `sto-core/TicTocVersions.hh`.

Implementations of concurrency control algorithms of these mechanisms are to be found in file `sto-core/ConcurrencyControl.hh`.

## References

[1] Dragojević, Aleksandar, Rachid Guerraoui, and Michal Kapalka. "Stretching transactional memory." ACM sigplan notices. Vol. 44. No. 6. ACM, 2009. [Paper (ACM membership required)](https://dl.acm.org/citation.cfm?id=1542494)

[2] Yu, Xiangyao, et al. "Tictoc: Time traveling optimistic concurrency control." Proceedings of the 2016 International Conference on Management of Data. ACM, 2016. [Paper](https://people.csail.mit.edu/devadas/pubs/tictoc.pdf)