`@command`
---------
A decorator to add command line parsing functionality to the function. The
returned function is the same as the original one, but with the `execute`
function added to it.

```python3
@command
def main(arg1, *, flag1=False):
    # Do stuff
```

### `@command.delegator`
### `NoMatchingDelegate`

`Argument`
----------

`subcommands`
-------------

`HashbangCommand`
-----------------
