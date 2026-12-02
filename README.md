# YOLO 車輛偵測

每位組員需蒐集並標記至少 100 張圖片。
影片來源最好是畫質清晰的固定鏡頭，[範例](https://youtu.be/wqctLW0Hb_0)

## 1. 蒐集圖片

1. 在 Windows 用 VS Code 開啟專案資料夾，建立自己的 Git 分支。
2. 開啟 `collect_images.ipynb`、選擇 Python kernel，依序執行環境設定與取樣的 cell。
3. 在參數 cell 填入自己的 `member_id`、YouTube 影片網址、開始時間、取樣間隔與張數，再執行取樣。圖片會存到 `dataset/images/`。
4. 若要更換影片或片段，修改參數後，重新執行「參數」和「取樣」兩個 cell，直到自己的圖片累積至少 100 張。

## 2. 標記車輛

1. 依 notebook 內的連結下載 LabelImg，解壓縮後將 `labelImg.exe` 放在專案根目錄。
2. 執行 notebook 最後一個 cell 開啟 LabelImg，確認左側格式顯示 **YOLO**。
3. 按 `W` 畫框，每輛車各框一次，類別統一選 `car`。完成一張後按 `Ctrl+S` 儲存，按 `D` 切換到下一張。
4. 第一次儲存後，確認 `dataset/labels/` 出現與圖片同名的 `.txt`。例如 `abc_000.jpg` 對應 `abc_000.txt`。

## 3. 提交資料

在自己的分支提交本次新增的 JPG 與對應的 TXT，再推送到 GitHub 並建立 Pull Request。請在 PR 說明填上影片來源與本次標記張數。

## 4. 訓練模型

1. 在實驗室4080顯卡上 clone此專案，確認miniconda與Pytorch安裝後執行 `train_model.ipynb` 。
2. 確認套件安裝成功、資料集也正常就開始訓練。
3. 下載測試影片並匯出模型推論影像到自己電腦 (一共要繳交兩部影片的推論結果)，可調整門檻值觀察結果。