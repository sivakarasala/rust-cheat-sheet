# rust-cheat-sheet

## Cargo Workspace

```
Init workspace root

cargo new <workspace_name>

Ex: cargo new wspace

Add workspace members

cd <workspace_name>

cargo new <subproject_name>

Example: cargo new ws_member

cargo new --lib <library_name>

Example: cargo new --lib my_library

Run and Test Workspace Members

To run a program:

cd <subproject_name>
cargo run

To run unit tests (for programs or libraries):
cargo test

Workspace Maintenance

cargo clean (from root)

Configuration Note
After running these commands, you must manually edit the Cargo.toml file at the workspace root to define the members.
[workspace]
members = [
    "subproject_name",
    "library_name",
]

Recent versions automatically add new members to members array.
```
