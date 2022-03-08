Welcome to the fiillplayer wiki!

基于ijkplayer 0.8.8开发的音视频播放器，大部分协议都支持。内置了x86与x64的so,下载代码后，可以先用AVD运行测试一下。

可以使用测试的视频URL测试在线播放功能。

http://storage.googleapis.com/exoplayer-test-media-1/mkv/android-screens-lavf-56.36.100-aac-avc-main-1280x720.mkv

悬浮框支持双指操作。可以设置倍速播放，音轨，旋转等。

可能会改动的类说明：

基于ijkplayer 0.8.8开发的音视频播放器，大部分协议都支持。内置了x86与x64的so,下载代码后，可以先用AVD运行测试一下。
可以使用测试的视频URL测试在线播放功能。
http://storage.googleapis.com/exoplayer-test-media-1/mkv/android-screens-lavf-56.36.100-aac-avc-main-1280x720.mkv
悬浮框支持双指操作。可以设置倍速播放，音轨，旋转等。

可能会改动的类说明：
{noformat}
├── activities
│   ├── AppActivity.java   ---以下3个活动的父类
│   ├── FileExplorerActivity.java   ---文件浏览活动
│   ├── PlayActivity.java   ---播放活动
│   ├── RecentMediaActivity.java   ---最近播放活动
│   └── SettingsActivity.java   ---设置活动
├── application
│   ├── FiillSettings.java   ---用于设置相关的功能实现
│   └── Option.java
├── content
│   ├── PathCursor.java 
│   ├── PathCursorLoader.java   ---以上两个类用于浏览文件夹的实现
│   └── RecentMediaStorage.java   ---最近播放数据库相关操作的实现
├── controller
│   ├── FiillPlayer.java 对IMediaPlayer   ---实现的一些抽象跟封装
│   ├── IPlayerListener.java 对ijkplayer   ---多个Listener实现的一些抽象
│   ├── PlayerManager.java 对FiillPlayer   ---或者其他自定义Player的管理
│   ├── ProxyPlayerListener.java   ---对StreamMediaController或者其他自定义播放控件的管理
│   ├── StreamMediaController.java    ---IPlayerListener的实现，播放控件的命令需要在这里实现
│   ├── VideoInfo.java
│   └── VideoView.java   ---ijkplayer的VideoView
├── fragments
│   ├── AspectRatioFragment.java    ---选择视频比例界面
│   ├── FileListFragment.java
│   ├── RecentMediaListFragment.java  
│   ├── SelectDialogFragment.java    ---播放界面功能选择菜单的父类
│   ├── SettingsFragment.java
│   ├── SpeedFragment.java    ---播放速度界面
│   └── TrackSelectorFragment.java    ---音轨选择界面
├── services
│   └── MediaPlayerService.java    ---主要是用于后台播放模式时候（活动都销毁了），作为IMediaPlayer的上下文
├── trackselector    --- 音轨相关的类
│   ├── TrackGroup.java
│   ├── TrackInfoWrapper.java
│   └── TracksAdapter.java
├── utils
│   └── Utils.java
└── widgets
    ├── FiillListPreference.java    ---设置界面相关的preference
    ├── FloatingOnTouchListener.java    ---悬浮框滑动以及双指操作实现
    ├── FloatWindowsManager.java    ---创建悬浮框以及配置悬浮框属性的类
    ├── IScalableDisplay.java
    ├── MeasureHelper.java
    ├── MediaPlayerCompat.java
    ├── ScalableTextureView.java
    ├── SelectDialogAdapter.java    ---播放界面选择框dialogfragment的adapter
    ├── TableLayoutBinder.java
    ├── UIHelper.java
    └── ViewQuery.java
{noformat}