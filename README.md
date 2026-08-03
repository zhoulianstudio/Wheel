# Under the Wheel

Interactive installation project using physical wheel rotation to control video playback.

## Recommended exhibition version

Use `04-exhibition-auto-fast-stop-cn.html` as the main exhibition version.

Open the same HTML file in two browser windows:

- Control page: add `?view=control` to the page URL.
- Projector page: add `?view=projector` to the page URL.

The exhibition version starts on the Dormitory to Main Building Cluster route. The video stays still when the physical wheel is still, plays when the wheel moves, and resets to the start after the route finishes.

## Version list

- `01-basic-twin-cn.html`: basic twin-page Chinese version. Map, handlebar view, and projector wheel view are synchronized. No physical wheel camera control.
- `02-red-tape-camera-debug-cn.html`: camera/debug version for red tape detection. Use this to inspect the camera preview, color mask, wheel region, and sensor readout.
- `03-motion-play-manual-start-cn.html`: manual-start motion version. Press start first; the video plays only when the physical wheel moves.
- `04-exhibition-auto-fast-stop-cn.html`: auto exhibition version. Recommended for installation use.


## 双子网站打开方式

这个项目的“控制页面”和“投影页面”不是两个不同的 HTML 文件，而是同一个 HTML 文件的两种打开模式。

以推荐版本为例：

- 控制页面：`04-exhibition-auto-fast-stop-cn.html?view=control`
- 投影页面：`04-exhibition-auto-fast-stop-cn.html?view=projector`

正式展览时，在电脑屏幕打开控制页面，在外接显示屏或投影仪上打开投影页面。没有双显示屏时，也可以在同一台电脑上开两个浏览器窗口左右分屏测试。

只要 `04-exhibition-auto-fast-stop-cn.html` 上传到了 GitHub，投影页面的代码也已经包含在里面，不需要再找另一个单独的投影文件。

## 中文版本说明

`01-basic-twin-cn.html`

基础双页面版。地图、车把视角、车轮投影视角可以同步播放，但还没有真正接入现实轮子的摄像头控制。

`02-red-tape-camera-debug-cn.html`

红色胶带识别调试版。重点是测试摄像头能不能识别轮子上的红色胶带，可以看遮罩、识别框、轮速读数，适合现场校准。

`03-motion-play-manual-start-cn.html`

手动启动的现实轮子控制版。需要先在操作页面按开始，然后轮子动视频才动，轮子停视频会停。适合测试现实轮子控制视频这个机制。

`04-exhibition-auto-fast-stop-cn.html`

展览自动版，也是最推荐正式展示用的版本。打开后默认是宿舍到主楼群路线，不需要观众选择路线；轮子不动时视频停，轮子转动时视频播放；视频播放完会自动回到起点。

## Assets

The map image is stored in `UnderTheWheelMap/assets/`.

Large video files are not included in this GitHub launch package. For full online playback, add the required video files to the same asset folder or host them externally, then update the video paths in the HTML files.

## Camera note

Camera access only works in a secure browser context, such as `https://` GitHub Pages, `http://localhost`, or a browser that allows local file camera access. If the browser blocks the camera, open the project through GitHub Pages or a local development server.