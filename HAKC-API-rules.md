### Background
An object is accessible to a code if either the object is new allocated in the same compartment with the code or the object's pointer with PAC is transferred to the compartment with the code.

### `check_hakc_access`
1. `autia` an address without `pacia` before will cause an exception `el1_fpac`.