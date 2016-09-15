# Here we test GitHub's wiki tool

## Let's add something

`code`

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

Lists:
* Milk
* Juice
* Cereal

Let's add attachments

![](http://code-bude.net/wp-content/uploads/2013/10/1372714624_github_circle_black.png)
