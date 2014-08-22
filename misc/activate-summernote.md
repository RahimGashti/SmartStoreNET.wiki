## How to activate _Summernote_ HTML Editor ##

[Summernote] [summernote] is a lightweight, "super simple WYSIWYG HTML editor" based on _Bootstrap_. It loads and initializes much faster than the default _TinyMCE_ editor. It also provides sophisticated code editing capabilities thanks to [CodeMirror] [codemirror]** integration.

If you're willing to sacrifice some *TinyMCE* comfort in favor of speed and better code editing, then *Summernote* is the right tool for you. Since V2 *SmartStore.NET* has built-in support for *Summernote*, but the feature is actually marked as _experimental_, because it is far from being finished at the moment. Once it reaches stable state (V1) we will eventually switch to *Summernote* as the default editor. Until then you have to turn it on _manually_:

* _Configuration > Settings > All Settings_
* Filter the column _Setting Name_ and search for a setting named _adminareasettings.richeditorflavor_ 
* Change the value _RichEditor_ to *_RichEditor.SummerNote_*
Now your HTML-Editor should look like this:


![Summernote][summernote-image]

[summernote-image]: images/summernote.png

[summernote]: http://hackerwins.github.io/summernote
[codemirror]: http://codemirror.net