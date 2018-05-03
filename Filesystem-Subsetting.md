In order to implement our vision of hierarchical containment, we restrict processes to only be able to see subsets of the filesystem tree that their parents can see.  This is implemented with "namespaces", which basically represent the root of a subtree of a mounted filesystem.  Each operation interacting with the filesystem is only with reference to a particular namespace.

### Example

If a process is in a namespace which has directories `a/ b/ c/`, it can restrict a child process's view of the filesystem to `b/` (and all lower items) by forking, lowering its namespace to `b/`, and execing the desired program.

### Associated system calls

 - `ns_change` allows a process to change its current working namespace.
 - `ns_copy` creates a duplicate of the specified namespace.
 - `ns_delete` deletes the specified namespace.
 - `ns_lower_root` moves the specified namespace for the current process to a lower level, specified by a path relative to the current namespace.
 - `ns_get_perms` returns the permissions associated with the specified namespace.  (Currently this is not associated with any restrictions, and is left for later implementation.)
 - `ns_remove_perms` allows a process to remove permissions associated with the specified namespace.