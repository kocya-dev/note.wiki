# WSL2環境でDeepSeek-OCRを使ってみる

### 参考資料

- [【ローカルAI】Deepseek-OCRを使ってみた話【OCR】](https://note.com/catap_art3d/n/n8e15b60506f1)
- [Ubuntu22.04へCUDA11.8環境を作る](https://note.com/teruaki_ishizaki/n/n3fa5589d0915)
- [DeepSeek OCR in WSL](https://zenn.dev/tilfin/scraps/b046db3c3c46b8)
- [WSL2でDeepSeek-OCRを試してみる](https://note.com/ngc_shj/n/nf1e1608f3d1f)

### 環境

- CPU Core i7-11700 
- RAM 16.0 GB
- GeForce RTX 3060 12GB

### WSL2でGPU/Cuda利用前提のセットアップ

- [https://github.com/vllm-project/vllm/releases/tag/v0.8.5](https://github.com/vllm-project/vllm/releases/tag/v0.8.5)から[vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl](https://github.com/vllm-project/vllm/releases/download/v0.8.5/vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl)をDLする
- [https://github.com/deepseek-ai/DeepSeek-OCR/](https://github.com/deepseek-ai/DeepSeek-OCR/)をcloneしておく

#### Pythonインストール

```shell
sudo apt -y update
sudo apt -y upgrade
sudo apt install python3
sudo apt install python3-pip
```

#### Cuda 13.0インストール

```shell
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt -y update
sudo apt -y upgrade
sudo apt-get -y install cuda-toolkit-13-0
```

#### 必要なパッケージのインストール (pytorchは本来cudaのバージョンに合わせるべきだが間違えた)

```shell
pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118
pip install vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl
cd <DeepSeekのリポジトリのパス>
pip install -r requirements.txt
pip install flash-attn==2.7.3 --no-build-isolation
```

### 実行

- DeepSeek-OCR/DeepSeek-OCR-master/DeepSeek-OCR-vllm/<入力ファイル>
- DeepSeek-OCR/DeepSeek-OCR-master/DeepSeek-OCR-vllm/config.py を編集 (以下例)
```
INPUT_PATH = 'in/test.pdf' 
OUTPUT_PATH = 'out'
```
- DeepSeek-OCR/DeepSeek-OCR-master/DeepSeek-OCR-vllm/以下に移動して入力ファイルに応じたスクリプトを実行
```
python3 run_dpsk_ocr_pdf.py
python3 run_dpsk_ocr_image.py
```

### 結果

- DeepSeek-OCRルートのPDF(22ページ)に対して、VRAMをほぼ限界まで利用して3分くらいで出力完了
- 精度はかなりのもの。pdfとほぼ同等のレイアウト。表はmarkdownなので表現の限界がある。htmlタグで表のセル結合などを表現していた。

### 補足

Ubuntuのパッケージ更新とインストールでディスクを25GBくらい持ってかれた

### 関連

- [DeepSeek-OCRをCPU環境でGradio Web UIとして動かす](https://qiita.com/suetaketakaya/items/378be40d71bedceaaf2e)
- [画像でテキストをトークン圧縮するDeepSeek-OCRがいろいろすごい](https://nowokay.hatenablog.com/entry/2025/10/22/200049)
- [DeepSeek-OCRにはランダム文字列が読めない](https://nowokay.hatenablog.com/entry/2025/10/23/173230)
- [DeepSeek-OCRの弱点をつく](https://nowokay.hatenablog.com/entry/2025/10/24/043944)