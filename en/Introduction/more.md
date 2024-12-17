![输入图片说明](https://foruda.gitee.com/images/1734058911021325898/b5d1f4b4_8436599.png "屏幕截图")

1. When the desktop is hidden (with options to continue playing and pause) [All interfaces are using x11 interfaces]
(Continue playing) No additional processing will be done
(Pause) means whether to enable monitoring for windows that exist in full screen. If there are windows that exist in full screen, stop playing the dynamic wallpaper,


2. Frame rate (options include default and 10-60), adjusting the frame rate by yourself can speed up or slow down the video. It is recommended not to modify it, just set it to default


3. Decoding (GPU auto vaAPI vdpao none other [can be written by oneself]) none is a soft decoding, while others are corresponding hard decoding. The default is GPU, and the decoding method can be adjusted according to different computers to choose the optimal solution. The best method is to use MPV to test each decoding, as the program is developed using libMPV


4. VO output defaults to empty or libmpv, which is essentially a thing that should not be changed in principle. Older versions require opengl cb or other methods, which are also related to mpv and can easily cause mpv pop ups when the window handle flies. In principle, libmpv should be used


5. Whether to display desktop icons (where desktop icons refer to the desktop carried by the program rather than the system desktop) Yes: Display No: Do not display


6. Is it placed on top of the original desktop? This is the window hierarchy relationship, where the desktop and wallpaper program go up and down? Yes: The fantasy wallpaper is one layer on the system desktop. No, the fantasy wallpaper is one layer below the OS desktop (bottom layer)


7. Desktop Transparency [Transparency of System Desktop] 0-100


8. Wallpaper Transparency [Fantascene Wallpaper Transparency] 0-100


9. Event penetration: Will mouse clicks penetrate to the next layer of the window? Yes: No prompt: Usually used as a layer on the system desktop in Fantascene wallpaper


10. Spark desktop icon font color [which is the desktop layer font color included in the Fantascene wallpaper program] prompt: When the desktop icon is displayed, it will be displayed


11. Language: Choose the programming language, the program is all Baidu API machine translation except for Chinese


12. Deepin/UOS environment [Since I don't have an UOS machine, Deepin should be similar to UOS, with a button written. Deepin has special operations, and Kylin also has them, but Kylin can currently recognize them]


13. Set the current working environment of Deepin to dynamic wallpaper [Set Deepin's default desktop wallpaper to a transparent wallpaper]. It is necessary to configure whether to display desktop icons or not, whether to place them on the original desktop, or not


14. Set the current working environment of Deepin to a regular wallpaper. The purpose of setting the default desktop wallpaper of Deepin to a regular wallpaper is to restore the original desktop of Deepin. Of course, this wallpaper is randomly set