BinDeps.jl

```
λ ~/.julia/v0.6/METADATA metadata-v2 $ find . -name 'requires' -exec grep -Hn 'BinDeps' {} \;
```


v0.3.22
  (check absolute path of powershell, accept lowercase `sha =` arguments)

  Since many people are reporting that powershell isn't being found on their path


v0.3.21
    Turn on precompilation
    This should fix the intermittent package loading failure on many packages that
    depends on BinDeps (Notably ZMQ and IJulia).

  Fix MethodError  https://github.com/jiahao/GSL.jl/pull/39



v0.3.20
  SHA.jl API change.

v0.3.19
  Fix #184

v0.3.17
  Fixed error #174