We use a custom and very basic format for sending data out of the CLI tool. All formatted data is returned via STDOUT. If you do nothing but write normal strings to STDOUT, then codewars.com will display each line as you would expect, unformatted (except of course, `<br>` tags will replace `/n`).

We support a small subset of commands that can be used to format output. They are:
- `<DESCRIBE::>`
- `<IT::>`
- `<PASSED::>`
- `<FAILED::>`
- `<ERROR::>`

Prefixing a new line with these commands will cause that line to be formatted. Since each new STDOUT line is considered a new peace of data, if you wish to format multiple lines as one item (such as a multi line "passed" message), then you must replace all `\n` line feed characters with the `<:LF:>` token. 

For example, in Ruby, if you wanted to write a multi-line passed message:

```ruby
def passed(msg)
  puts "<PASSED::>#{msg.gsub("/n", "<:LF:>")}"
end
```