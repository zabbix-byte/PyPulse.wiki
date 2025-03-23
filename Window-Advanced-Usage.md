**Window Advanced Usage** 💡

Advanced functions for your window. More will be added in the future.

<html>
<body>
<h2>Parameters</h2>

Parameter | Description | Default Value | Icon
-- | -- | -- | --
url | The URL for the internal HTTP server. | localhost:{Vars.INTERNAL_HTTP_SERVER_PORT} | 🌐
title | The title of the window. | self.kwargs['title'] | 🏷️
icon | Path to the window icon. | self.kwargs.get('icon_path') | 🖼️
size | The dimensions (width, height) of the window. | (self.kwargs['window_size_x'], self.kwargs['window_size_y']) | 📏
debug | Enable or disable debug mode. | self.kwargs.get('debug') | 🐛
log_file | Path to the debug log file. | self.kwargs.get('debug_file_name') | 📄
border_less | Removes window borders if set to True. | self.kwargs.get('border_less') | 🔲
caption | Sets a titlebar caption. | self.kwargs.get('titlebar_caption') | 🏷️
maximize | Disables the maximize button if True. | self.kwargs.get('titlebar_no_button_maximize') | 🔼
minimize | Disables the minimize button if True. | self.kwargs.get('titlebar_no_button_minimize') | 🔽
resize | Allows resizing if True, disables if False. | self.kwargs.get('resize', True) | 🔄


<h3>Notes</h3>
<ul>
<li><code inline="">resize</code> is <code inline="">True</code> by default, allowing window resizing.</li>
<li>If <code inline="">border_less</code> is enabled, window decorations may be removed.</li>
<li>Debug mode (<code inline="">debug</code>) helps track issues by logging detailed information.</li>
<li>The <code inline="">icon</code> parameter requires a valid image path for customization.</li>
</ul>
<p>📌 <em>Make sure to configure the parameters according to your application needs!</em> 🚀</p></body></html><!--EndFragment-->
</body>
</html>