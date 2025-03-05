"persistence client" used for reading or writing to 5F

note: 5F cannot be written to during an update.

- `[options] <type>:<namespace>:<key>[:<byte offset>[.<bit offset>]] [<value> [<mask>  [<offset in byte>]]]` type: i=int, b=blob, s=string

Example (write address bit): `pc b:0x5F22:0x22AD:7.7 1`

Example (read release version): `pc b:46924065:401`

Example (read coding): `pc b:0x5F22:0x600`

Exmaple (read adaptations): `pc b:0x5F22:0x22AD`