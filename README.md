<h2>TensorFlow-FlexUNet-Image-Segmentation-Mediastinal-Lymph-Node-CT-Subset (2026/11/29)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Mediastinal Lymph Node CT Subset</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 512x512-pixel PNG 
<a href="https://www.kaggle.com/datasets/suvadipchakraborty/mediastinal-lymph-node-seg-ct-dataset">
Mediastinal-Lymph-Node-SEG CT dataset</a> by Suvadip Chakraborty
<br><br>
<hr>
<b>Actual Image Segmentation for Mediastinal-Lymph-Node-CT Images of 512x512 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks except for the first case. <br>
<br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1003_5.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1003_5.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1003_5.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1062_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1062_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1062_27.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1178_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1178_4.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1178_4.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The dataset used here was taken from the following Kaggle:<br><br>
<a href="https://www.kaggle.com/datasets/suvadipchakraborty/mediastinal-lymph-node-seg-ct-dataset">
Mediastinal-Lymph-Node-SEG CT dataset</a> <br>
<b>High-quality CT imaging dataset with expert lymph node annotations</b>
<br>by Suvadip Chakraborty
<br><br>
The following explanation (exerpt) was taken the website above.
<br><br>
<b>About Dataset</b><br>
<b>Mediastinal Lymph Node - Processed 2D Axial Dataset</b><br>
This dataset consists of standardized 2D axial PNG slices and corresponding segmentation masks derived from the TCIA Mediastinal-Lymph-Node-SEG collection.
<br><br>
<b>About the Data (TCIA Description)</b><br>
The dataset focuses on patients with lymphadenopathy (swelling of lymph nodes) due to various cancers or infections.
<ul>
<li>
Subjects: 513 patients with various primary cancers (Breast, Lung, Lymphoma, etc.).
</li>
<li>
Annotation: Manual delineation performed by radiologists using 3D Slicer.
</li>
<li>
Goal: Develop quantification and segmentation tools for heterogeneous CT data.
</li>
</ul>
<br>
For more information, please refer to 
<a href="https://www.cancerimagingarchive.net/collection/mediastinal-lymph-node-seg/">
Mediastinal-Lymph-Node-SEG | Mediastinal Lymph Node Quantification (LNQ): Segmentation of Heterogeneous CT Data
</a>
<br><br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by/4.0/">Attribution 4.0 International (CC BY 4.0) </a>
<br>
<br>
<h3>
2. Mediastinal-Lymph-Node-CT ImageMask Dataset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this Mediastinal-Lymph-Node-CT Segmentation model,
 please download the Kaggle <a href="https://www.kaggle.com/datasets/suvadipchakraborty/mediastinal-lymph-node-seg-ct-dataset">
Mediastinal-Lymph-Node-SEG CT dataset</a>. <br>
However, in this experiment, we used half of the original dataset for simplicity, and furthermore 
rotated them 90 degrees clockwise.<br>
<pre>
./dataset
└─Mediastinal-Lymph-Node-CT
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
         ├─images
         └─masks
</pre>
<br>
<b>Mediastinal-Lymph-Node-CT Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/Mediastinal-Lymph-Node-CT_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is large enough to use for the
 training set of our segmentation model.
<br><br>
<h3>2.2 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the Mediastinal-Lymph-Node-CT TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for Mediastinal-Lymph-Node-CT 2 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
; Mediastinal-Lymph-Node-CT RGB color map dict for 1+1 classes.
;      Background: black,  Pneumonia: white
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 

As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 13,14,15)</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 28,29,30)</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 30.<br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/train_console_output_at_epoch30.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for Mediastinal-Lymph-Node-CT.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/evaluate_console_output_at_epoch30.png" width="1024" height="auto">
<br><br>Image-Segmentation-Mediastinal-Lymph-Node-CT

<a href="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this Mediastinal-Lymph-Node-CT/test was low, but dice_coef_hybrid 
was not high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0053
dice_coef_hybrid,0.8673
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for Mediastinal-Lymph-Node-CT.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Mediastinal-Lymph-Node-CT Images of 512x512 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks 
except for the second and fourth cases.<br>
<br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1002_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1002_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1002_1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1015_5.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1015_5.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1015_5.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1062_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1062_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1062_27.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1092_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1092_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1092_17.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1122_8.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1122_8.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1122_8.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/images/1224_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test/masks/1224_27.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Mediastinal-Lymph-Node-CT/mini_test_output/1224_27.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1.  Segmentation of mediastinal lymph nodes in CT with anatomical priors</b>
Tejas Sudharshan Mathai, Bohan Liu, Ronald M Summers <br>
<a href="https://link.springer.com/article/10.1007/s11548-024-03165-4">
https://link.springer.com/article/10.1007/s11548-024-03165-4</a>
<br><br>
<b>2. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
