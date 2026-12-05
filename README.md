this repo is an implementation of matterport mask rcnn on the
kangaroo dataset.
the matterport's implementation requires old keras.engine to 
run which was dicontinued with the newer versions. In this 
implementation I have used the pretrained resnet50_fpn model
with default weights.
# kangaroo
A dataset of 183 images and annotations for kangaroo detection.
Get the dataset at the following url https://github.com/experiencor/kangaroo
There is some sort of problem with image id 90 as during training
it gave the error "00090.jpg image file is truncated (20 bytes not processed)". I have removed it from the training. If you plan to 
use it as source material be sure to do something about it.

I trained this model on CPU and as such I had to settle for small(only 
5) epochs. I recommend you use GPU infact this code already takes care of that. It will automatically prefer GPU for training if system has it.
the last cell in the notebook is used to detect the defected file. you can remove it from you implementation.

Also the second last cell will only show you epochs. Mine shows alot of numbers because I was looking for something and had modified the code as such. I have already removed it and cleaned the code but because I am training on a CPU I couldn't wait for multiple hours and train the model again just so I get clean output.

my implementation showed the accuracy of roughly 86% however this is no
near the optimum value. I suggest you increase the number of epochs.
Also because of the stochastic nature of this algorithm your accuracy and loss will likely be different. I suggest you train it multiple times
and take average.

If you want to understand the idea of mask RCNN i suggest you look at the real implementation of matterport at the following link
https://machinelearningmastery.com/how-to-train-an-object-detection-model-with-keras/ .
You can use this code in combination as doing so will result in you not needing to downgrade as newer implementations don't support keras.engine.