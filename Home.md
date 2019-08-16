Welcome to the colab wiki!

파일 업로드 하기
from google.colab import files
uploaded = files.upload()

구글 드라이브 마운트하기
from google.colab import drive
drive.mount('/gdrive', force_remount=True)

GPU 사양 보기
!nvidia-smi