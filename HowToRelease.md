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

for example:

```ruby
class Kubetail < Formula
  desc "Tail/follow logs from multiple Kubernetes pods at the same time. This is the same as running 'kubectl logs -f' but for multiple pods."
  homepage "https://github.com/johanhaleby/kubetail"
  url "https://github.com/johanhaleby/kubetail/archive/1.0.0.tar.gz"
  version "1.0.0"
  sha256 "651da64bc3b57c2a9d37dbc4af7e28ddb7903eb3b8965e5efeef0ab6cc97f3e8"

  def install
    bin.install 'kubetail'
  end
end
```