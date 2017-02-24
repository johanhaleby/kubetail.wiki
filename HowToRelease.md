# Homebrew

1. Create a release using [github-release](https://github.com/aktau/github-release), for example:

	```bash
	$ GITHUB_TOKEN=<github release token> github-release release --user johanhaleby --repo kubetail --tag 1.1.0 --name "Kubetail 1.1.0" --description "Next minor version"
	```
2. Update the [kubetail.rb] at the [homebrew-kubetail](https://github.com/johanhaleby/homebrew-kubetail) project (https://github.com/johanhaleby/homebrew-kubetail/blob/master/kubetail.rb) (see also [How to Create and Maintain a Tap](https://github.com/Homebrew/brew/blob/master/docs/How-to-Create-and-Maintain-a-Tap.md))
  1. Point to the latest released version
  2. To generate a sha do:
    
    `$ wget https://github.com/johanhaleby/kubetail/archive/1.1.0.tar.gz`
    
    `$ shasum -a 256 1.1.0.tar.gz`

## Non-tap release:

`kubetail` is probably not eligable for a full brew release. But if this happens one should follow the instructions [here](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md) and use this forumla template:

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
  desc "Tail logs from multiple Kubernetes pods at the same time"
  homepage "https://github.com/johanhaleby/kubetail"
  url "https://github.com/johanhaleby/kubetail/archive/1.0.0.tar.gz"
  sha256 "651da64bc3b57c2a9d37dbc4af7e28ddb7903eb3b8965e5efeef0ab6cc97f3e8"

  def install
    bin.install "kubetail"
  end

  test do
  end
end
```