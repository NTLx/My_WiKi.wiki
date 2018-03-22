# Git based wiki -- gollum

## install

> for Mac OS High Serria

```bash
xcode-select --install
brew install icu4c
brew install libxml2
sudo gem update --system
sudo gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c --with-cxxflags=\'-Wno-reserved-user-defined-literal -std=c++11\'
sudo gem install pkg-config
sudo gem install -n /usr/local/bin nokogiri -- --use-system-libraries
sudo gem install -n /usr/local/bin gollum
```

> Use `--no-ri` with `gem install` to avoid the long waiting.

[Home](/home)