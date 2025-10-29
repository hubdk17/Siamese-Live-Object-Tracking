# Siamese-Live-Object-Tracking
usage of siamese pretrained models to track objects live
🧠 SiamRPN++ Live Object Tracking (PySOT Implementation)
📌 Overview

This repository demonstrates a live object tracking implementation using the SiamRPN++ model from the PySOT (Python Siamese Object Tracking)
 framework.

The tracker runs in real-time using a webcam feed and leverages a ResNet-50 backbone with depthwise cross-correlation (DW-Xcorr).

⚙️ Requirements

Create and activate a clean environment first:

conda create -n pysot38 python=3.8 -y
conda activate pysot38


Install dependencies:

pip install -r requirements.txt
pip install cython==0.29.21
pip install torch==1.7.1+cu110 torchvision==0.8.2+cu110 -f https://download.pytorch.org/whl/torch_stable.html
python setup.py build_ext --inplace


You’ll also need Microsoft C++ Build Tools if you’re on Windows:
👉 Download here

📁 Folder Structure
pysot/
│
├── experiments/
│   └── siamrpn_r50_l234_dwxcorr/
│       ├── config.yaml
│       └── model.pth
│
├── tools/
│   └── demo.py
│
├── pysot/
│   ├── core/
│   ├── datasets/
│   ├── models/
│   └── utils/

📥 Model Download

From the official PySOT Model Zoo
:

Model	Backbone	Download
SiamRPN++ (R50 DW-Xcorr)	ResNet-50	Download model

Rename the model:

mv siamrpn_r50_l234_dwxcorr.pth model.pth


and place it under
experiments/siamrpn_r50_l234_dwxcorr/

▶️ Run Live Tracking

Once setup is complete, run:

python tools/demo.py --config experiments/siamrpn_r50_l234_dwxcorr/config.yaml --snapshot experiments/siamrpn_r50_l234_dwxcorr/model.pth


🖥️ The webcam window will open.
Press Q to quit.

🎯 Output Example

The tracker draws a bounding box around the target object in real-time and follows it frame-by-frame.

📚 Acknowledgments

This implementation is built upon:

PySOT: Learning Discriminative Model Prediction for Tracking (CVPR 2019)
🔗 https://github.com/STVIR/pysot

SiamRPN++: Evolution of Siamese Visual Tracking with Very Deep Networks
🔗 Paper

🧾 Citation

If you use this work, please cite the original authors:

@inproceedings{li2019siamrpn++,
  title={SiamRPN++: Evolution of Siamese Visual Tracking with Very Deep Networks},
  author={Bo Li and Wei Wu and Qiang Wang and Fangyi Zhang and Junliang Xing and Junjie Yan},
  booktitle={IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2019}
}

🚀 Author Notes

This repository is a hands-on demonstration and minimal setup for real-time object tracking using SiamRPN++.
It is adapted and simplified for educational and reproducibility purposes.
