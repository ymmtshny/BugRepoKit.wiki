
```
macbookair:Desktop shinyayamamoto$ pod lib create BugRepoKit
Cloning `https://github.com/CocoaPods/pod-template.git` into `BugRepoKit`.
Configuring BugRepoKit template.
/Users/shinyayamamoto/.rbenv/versions/2.3.0/lib/ruby/2.3.0/rubygems/core_ext/kernel_require.rb:120:in `require': cannot load such file -- colored2 (LoadError)
	from /Users/shinyayamamoto/.rbenv/versions/2.3.0/lib/ruby/2.3.0/rubygems/core_ext/kernel_require.rb:120:in `require'
	from /Users/shinyayamamoto/Desktop/BugRepoKit/setup/TemplateConfigurator.rb:2:in `<top (required)>'
	from ./configure:5:in `require_relative'
	from ./configure:5:in `block in <main>'
	from ./configure:4:in `each'
	from ./configure:4:in `<main>'

To learn more about the template see `https://github.com/CocoaPods/pod-template.git`.
To learn more about creating a new pod, see `http://guides.cocoapods.org/making/making-a-cocoapod`.
```

colored2が無いよとのことなので、
```
$ gem install colored2
```