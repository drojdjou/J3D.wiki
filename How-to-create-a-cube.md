_Note: Please refer to the [Hello Cube](http://www.everyday3d.com/j3d/demo/000_HelloCube.html) demo to see this code at work._

Here's a complete code listing to make a red rotating cube animation with J3D. Place this code inside a `\<script\>` tag in your document's `\<head\>` section:

	<script type="text/javascript" src="j3d.js"></script>
	<script>

	var engine, cube, light;
	
	window.onload = function() {

		engine = new J3D.Engine();	
		engine.setClearColor(J3D.Color.white);
		engine.scene.ambient = new J3D.Color(.5, .5, .5, 1);
		
		light = new J3D.Transform();
		light.light = new J3D.Light(J3D.DIRECT);
		light.light.color = new J3D.Color(.5, .5, .5, 1);
		light.light.direction = new v3(1, 0, 1).norm();
		
		cube = new J3D.Transform();
		cube.geometry = J3D.Primitive.Cube(1, 1, 1);		
		cube.renderer = new J3D.Phong();
		cube.renderer.color = new J3D.Color(1,0,0,1);
		
		engine.camera = new J3D.Camera();
		engine.camera.transform.position.z = 4;

		engine.scene.add(engine.camera.transform, cube, light);
		draw();
	}
	
	function draw() {
		cube.rotation.x += Math.PI * J3D.Time.deltaTime / 6000;
		cube.rotation.y += Math.PI/2 * J3D.Time.deltaTime / 3000;
		engine.render();
		requestAnimationFrame(draw);
	}

	</script>

The main element of any J3D application is the `engine` object - you need to create and instance of `J3D.Engine` before you can do anything else. The engine will take care of creating a `canvas` element in your document and getting it's webgl context. 

Back to wiki [[Home]] page.

