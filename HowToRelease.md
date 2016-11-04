# Homebrew

1. Create a release using [github-release](https://github.com/aktau/github-release)
2. Following instructions [here](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md) and use this forumla template:

```ruby
require 'formula'

class MyBashScripts < Formula
  homepage 'http://example.com'
  head 'https://github.com/user/my-bash-scripts.git'

  def install
    bin.install 'script1', 'script2', 'script3'
  end
end
```