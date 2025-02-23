# Macros

Macro heavy code can be very dificult to read, because it doesn't have strict semantics. When possible we try to avoid creating macros. Providing macros as part of the public API should be avoided at all cost, since after stabilizing a macro, it is essetialy impossible to update it (derive macros are an exception when written well).

## Internal macro scoping

Code using proc macros can also be very difficult to read - even if private in the library - this is why we want to generally avoid it and instead use functions or generics. Sometimes, however, a macro is the only way to avoid repeating the same block of code a lot. In these cases, specific macros are preffered over more generic ones. When using macros, always make sure the usage is isolated from the rest of the codebase - a good usage of proc macros is implementing a trait for multiple similar structs (where a generic implementation using derive macros doesn't make sense). A good rule is, that a proc macro should always be private to a module.