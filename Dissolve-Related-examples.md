# Sample 1 - polygon layer with connected features with no attributes selected. 
![1](https://user-images.githubusercontent.com/94178591/162725677-e3227820-3d16-4657-97ef-d61afc0df9d3.PNG)

As a result we receive a layer with a single feature.
![2](https://user-images.githubusercontent.com/94178591/162726139-ae2d8af4-10ab-4572-b28a-acb62543c45b.PNG)
# Sample 2 - polygon layer with connected features and one attribute selected.
![3](https://user-images.githubusercontent.com/94178591/162726406-130c4fa5-7cea-42f6-8da6-7e5902d0277e.PNG)

This time only features with the same "poziom" attribute value are dissolved.
![4](https://user-images.githubusercontent.com/94178591/162726610-2185570c-b14a-43f0-adc1-16f6a8f52d4a.PNG)
# Sample 3 - line layer with connected and disconnected features with no attributes selected.
![5](https://user-images.githubusercontent.com/94178591/162726722-308b1ef2-cdae-4253-b3a2-72c2c166b38a.PNG)

As a result we receive a layer with several disconnected features.

![6](https://user-images.githubusercontent.com/94178591/162727167-78f46963-3b0f-4c51-98fa-3770a338f165.PNG)

Let's zoom in...

![7](https://user-images.githubusercontent.com/94178591/162727192-980dd4ec-e19e-4ed4-ba5c-dc5dfb0baa4f.PNG)
# Sample 4 - line layer with connected and disconnected features and one attribute selected.
![8](https://user-images.githubusercontent.com/94178591/162727397-dc3de8af-552c-4fad-8576-45a642d3ba87.PNG)

This time we get a new layer with features, that are dissolved only if they are connected and share "naz_rzeki" attribute value.
![9](https://user-images.githubusercontent.com/94178591/162727762-d0284a85-6780-443c-a3c5-e3edb1a4f56a.PNG)
# Sample 5 - line layer with "keep arcs singlepart" selected.
![10](https://user-images.githubusercontent.com/94178591/184080852-422f8825-5ecf-44a6-b10f-658c52e8a7a6.PNG)

As a result we receive a layer with singlepart objects. Multipart to singlepart will not divide features to their previous state.