In order to maintain consistency across all lessons and contributions, this guide defines a set of styles to be used throughout.

## Elixir Code

+ Use `elixir` code blocks
+ Keep examples simple when possible
+ Module definitions should not include the IEx prompt

## IEx Output

+ Use `elixir` code blocks
+ Do not include line number in iex prompt (i.e. `iex>` vs `iex(1)>`).  This can be configured with `IEx.configure(default_prompt: "%prefix>")`:

```elixir
iex(2)> IEx.configure(default_prompt: "%prefix>")
:ok
iex> case :ok do
...> :ok -> "Hi"
...> _ -> "Other"
...> end
"Hi"
```

## Terminal Output

+ Use `shell` code blocks
+ Terminal prompt character should be `$`:

```shell
$ mix deps.get
$ mix docs
```

## Lists

+ Lists should not be numbered
+ Use `-` when separating a word and its definition:

```markdown
+ `@moduledoc` - For module level documentation.
```