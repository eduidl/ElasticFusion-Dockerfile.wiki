Welcome to the ElasticFusion-Dockerfile wiki!

``````diff
diff --git a/Core/src/Utils/GPUConfig.h b/Core/src/Utils/GPUConfig.h
index ea3b395..afeabb9 100644
--- a/Core/src/Utils/GPUConfig.h
+++ b/Core/src/Utils/GPUConfig.h
@@ -120,6 +120,11 @@ class GPUConfig
             rgbResMap["GeForce GTX 1070"] = std::pair<int, int>(256, 464);
             so3StepMap["GeForce GTX 1070"] = std::pair<int, int>(256, 48);
 
+            icpStepMap["GeForce GTX 1080"] = std::pair<int, int>(256, 80);
+            rgbStepMap["GeForce GTX 1080"] = std::pair<int, int>(128, 80);
+            rgbResMap["GeForce GTX 1080"] = std::pair<int, int>(512, 416);
+            so3StepMap["GeForce GTX 1080"] = std::pair<int, int>(112, 96);
+
             if(icpStepMap.find(dev) == icpStepMap.end())
             {
                 std::stringstream strs;
```