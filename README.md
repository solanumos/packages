# packages

The packages of SolanumOS, as its computers fetch them. An installed SolanumOS knows this address already, and checks every list against the key `7202 4331 8723 5430 BF57 35C7 E4F5 E372 1CFD 6621`.

- `dists/chert` lists what everyone gets.
- `dists/chert-next` lists new versions while they're being tried.
- `pool` holds the packages.

Each package is built from a signed tag. Its fields `Git-Tag` and `Git-Commit` say which one, and the source is in the repositories of [solanumos](https://github.com/solanumos).
