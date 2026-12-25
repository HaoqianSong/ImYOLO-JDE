# Improved YOLO-JDE
Paper Title: "Task-decoupled joint person detection and embedding-based posture recognition for UAV search and rescue". This project proposes a novel joint network for human detection and pose recognition, designed for UAV-based search and rescue missions to assess the status—such as entrapment or injury severity—of individuals in distress.


# Dataset
Click [here](https://ieee-dataport.org/documents/search-and-rescue-image-dataset-person-detection-sard) to download the SARD dataset. Please refer [here](https://github.com/HaoqianSong/ImYOLO-JDE/tree/main/data/SARD/labels) for details on the training, validation, and test splits.

Click [here](https://surbhi-31.github.io/Aeriform-in-action/) to download the Aeriform in-action dataset. Please refer [here](https://github.com/HaoqianSong/ImYOLO-JDE/tree/main/data/AeriformIn-action/labels) for details on the training, validation, and test splits.

# Models
The model will be released soon.


# Install Dependencies
```
wget https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu11torch2.2cxx11abiFALSE-cp311-cp311-linux_x86_64.whl
conda create -n ImYOLO-JDE python=3.11
conda activate ImYOLO-JDE
pip install -r requirements.txt
pip install -e .
```
