# YOLACT++構築

## 環境
* Cuda compilation tools, release 10.0, V10.0.130
* Python 3.7.3
* gcc version 7.3.0 (GCC)

## 参照
本家git: https://github.com/dbolya/yolact

## インストール
```
$ git clone https://github.com/dbolya/yolact.git
$ cd yolact
# 仮想環境にしておく
$ pip install cython
$ pip install opencv-python pillow==6.2.1 pycocotools matplotlib

```
## セットアップ(yolact++)
```
$ cd external/DCNv2
$ python setup.py build develop
```

## 学習済みモデルで推論
1. 学習済みモデルをダウンロード
    https://drive.google.com/file/d/15id0Qq5eqRbkD-N3ZjDZXdCvRyIaHpFB/view?usp=sharing
1. 推論を実行
   * 画像  

    ```
    $ python eval.py 
        --trained_model=weights/yolact_base_54_800000.pth  
        --score_threshold=0.15 
        --top_k=15 
        --images=path/to/input/folder:path/to/output/folder
    ```
    * 動画

    ```
    $ python eval.py 
        --trained_model=weights/yolact_base_54_800000.pth 
        --score_threshold=0.15 
        --top_k=15 
        --video_multiframe=4 
        --video=input_video.mp4:output_video.mp4
    ```



## オリジナルデータで学習
1. coco形式でデータセットを準備(画像+JSON)
1. 学習前のモデルをダウンロード
   * Resnet50  
    https://drive.google.com/file/d/1Jy3yCdbatgXa5YYIdTCRrSV0S9V5g1rn/view?usp=sharing
   * Resnet101  
    https://drive.google.com/file/d/1tvqFPd4bJtakOlmn-uIA492g2qurRChj/view?usp=sharing
   * Darknet53  
    https://drive.google.com/file/d/17Y431j4sagFpSReuPNoFcj9h7azDTZFf/view?usp=sharing


1. configファイルを修正(2箇所)
    1. データベース定義を記入  
    ```  
        # data/config.py

        test_dataset = dataset_base.copy({
            'name': 'Test Dataset',

            'train_images': 'path_to_training_images',
            'train_info':   'path_to_training_annotation',

            'valid_images': 'path_to_validation_images',
            'valid_info':   'path_to_validation_annotation',

            'has_gt': True,
            'class_names': ('my_class_id_1', 'my_class_id_2', 'my_class_id_3', ...)
        })
    ```

    1. デフォルトのconfigファイルを変更  
    ```
        # data/config.py

        yolact_base_config = coco_base_config.copy({
            'name': 'yolact_base',

            # Dataset stuff
            # 'dataset': coco2017_dataset,
            # Original Dataset
            'dataset': test_dataset,

            # 'num_classes': len(coco2017_dataset.class_names) + 1,
            'num_classes': len(test_dataset.class_names) + 1,
    ```

1. 学習を実行  
    * モデルに応じてconfigは変更  
    * save_folder内に初期モデル(resnet50-19c8e357.pth)を格納

    ``` 
    $ python train.py --config=yolact_plus_resnet50_config --save_folder=/path/to/workspace/ --save_interval=10000
    ```

1. モデル精度評価

* jsonファイル出力

```
# Output a COCOEval json to submit to the website or to use the run_coco_eval.py script.
# This command will create './results/bbox_detections.json' and './results/mask_detections.json' for detection and instance segmentation respectively.
python eval.py --trained_model=weights/yolact_base_54_800000.pth --output_coco_json
```