# How to sent CompressImage

## Create rostopic Publisher camera msg as CompressedImageMsg
1. Please name your Script something significant. In my case, I name my CompressedImage mseeage as CameraMsg.
2. Please set "camera/image/compressed as your own topic name
``` cs
public class CameraMsg : ROSBridgePublisher {
	public static string GetMessageTopic() {
		return "camera/image/compressed";
	}  

	public static string GetMessageType() {
		return CompressedImageMsg.GetMessageType();
	}

	public static string ToYAMLString(CompressedImageMsg msg) {
		return msg.ToYAMLString();
	}
}
```

## Transform and Publish CompressedImage to ROS
### Publish the image
1. set format as "jpeg"
2. data transfer form camera to byte[ ] (See below)
3. get_time() (See below)
4. publish CameraMsg (See above). Make sure you get the right Script name
``` cs
void SendImage(){
	string format = "jpeg";

	byte[] data = cameraTF(cam);

	CompressedImageMsg msg = new CompressedImageMsg(get_time(), format, data);
	ros.Publish(CameraMsg.GetMessageTopic(), msg);

	count++; // count it by yourself	
}
```
### Transfor form Unity Camera to RosBridge byte[ ]
This is Transforming code I found it [online](https://docs.unity3d.com/ScriptReference/Camera.Render.html). It transfer Camera to Texture2D than byte[ ]. Please copy and paste it in your code if is needed.
``` cs
byte[] cameraTF(Camera camera)
{
	RenderTexture.active = camera.targetTexture;
	camera.Render();
	Texture2D captured = new Texture2D(camera.targetTexture.width, camera.targetTexture.height);
	captured.ReadPixels(new Rect(0, 0, camera.targetTexture.width, camera.targetTexture.height), 0, 0);
	captured.Apply();

	return captured.EncodeToJPG();
}
```
### Get time to set ros stamp
This part is goig to gave your ros CompressedImage a pipline add it if is needed.
``` cs
HeaderMsg get_time()
{
	DateTime now_time = DateTime.Now;
	int second = now_time.Second - cam_start_time.Second;
	int milli = now_time.Millisecond-cam_start_time.Millisecond;
	
	TimeMsg time_msg = new TimeMsg(second, milli);
	HeaderMsg header_msg = new HeaderMsg(count, time_msg, "camera");
	return header_msg;
}
```

