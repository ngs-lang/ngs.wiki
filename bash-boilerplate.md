This page list code comparisons between bash and Next Generation Shell, specifically ones that are longer in bash (or longer when implemented correctly as opposed to usually).

Note this is WIP.

## exit_with_message

### bash

In many scripts, we see something like this function:

```
exit_with_message () {
  echo $1 >&2
  exit 1
}
```

Specifically this snippet is from [alexzautke/install-fhir-packages/install-fhir-packages.sh](https://github.com/alexzautke/install-fhir-packages/blob/cf46137f75c94b395cef3a71086bd715a6e4b3ea/install-fhir-packages.sh)

### NGS

In NGS, code that is very similar to `exit_with_message` is already in the standard library. Code like `exit_with_message` should never appear in your NGS script.

Use: `exit("your own message")`

