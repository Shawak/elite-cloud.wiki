

### Example

```javascript
(function() {

	var settings = elite_cloud.getSettings({
		color: 'red'
	});

	var html = '<div id="example" style="width: 50px; height: 50px; background-color: ' + settings.color + '"></div>';
	$('body').prepend(html).append(function() {
		$('#example').click(function() {
			var newColor = settings.color == 'red' ? 'blue' : 'red';
			$('#example').css('background-color', newColor);
			settings.color = newColor;
			elite_cloud.setSettings(settings);
		});
	});

})();
```