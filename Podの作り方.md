## pod lib create [名前]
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

## colored2が無いよとのことなので、
```
$ gem install colored2
```

## もう一度トライ
```
macbookair:Desktop shinyayamamoto$ pod lib create BugRepoKit
Cloning `https://github.com/CocoaPods/pod-template.git` into `BugRepoKit`.
Configuring BugRepoKit template.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.

------------------------------

To get you started we need to ask a few questions, this should only take a minute.

If this is your first time we recommend running through with the guide: 
 - http://guides.cocoapods.org/making/using-pod-lib-create.html
 ( hold cmd and double click links to open in a browser. )


What language do you want to use?? [ Swift / ObjC ]
 > Swift

Possible answers are [ Swift / ObjC ]
 > Swift

Would you like to include a demo application with your library? [ Yes / No ]
 > Yes

Which testing frameworks will you use? [ Quick / None ]
 > None

Would you like to do view based testing? [ Yes / No ]
 > Yes
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
security: SecKeychainSearchCopyNext: The specified item could not be found in the keychain.

Running pod install on your new library.

Analyzing dependencies
Fetching podspec for `BugRepoKit` from `../`
Downloading dependencies
Installing BugRepoKit (0.1.0)
Installing FBSnapshotTestCase (2.1.4)
Generating Pods project
Integrating client project

[!] Please close any current Xcode sessions and use `BugRepoKit.xcworkspace` for this project from now on.
Sending stats
Pod installation complete! There are 2 dependencies from the Podfile and 2 total pods installed.

 Ace! you're ready to go!
 We will start you off by opening your project in Xcode
  open 'BugRepoKit/Example/BugRepoKit.xcworkspace'

To learn more about the template see `https://github.com/CocoaPods/pod-template.git`.
To learn more about creating a new pod, see `http://guides.cocoapods.org/making/making-a-cocoapod`.
```

## podspecを編集しよう。
編集後、チェックする。
```
pod lib lint BugRepoKit.podspec
```

## README.mdの編集

## ソースコードの配置
Pod/Classes/ReplaceMe.swiftを削除し、同階層のPod/Classes/以下に自作のライブラリファイルを配置します。

## 参考
[CocoaPodsに自作ライブラリを登録](http://qiita.com/taji-taji/items/e23373f9b8124de728a2)