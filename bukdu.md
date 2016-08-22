# Bukdu 🌌

Bukdu is a web development framework for Julia.
It's influenced by Phoenix framework (http://www.phoenixframework.org).

```julia
importall Bukdu

type WelcomeController <: ApplicationController
end

index(::WelcomeController) = "hello world"

Router() do
    get("/", WelcomeController, index)
end

Bukdu.start(8080)

# Bukdu.stop()
```