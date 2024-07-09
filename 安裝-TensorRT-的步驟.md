RTX 2080 支持 TensorRT。以下是下載和安裝 TensorRT 的步驟：

下載 TensorRT
前往 NVIDIA 開發者網站：
[TensorRT 下載頁面](https://developer.nvidia.com/tensorrt)

登入或註冊帳戶：
如果你還沒有 NVIDIA 開發者帳戶，需先註冊帳戶並登入。

選擇合適的 TensorRT 版本：
在下載頁面上選擇與你的操作系統和 CUDA 版本相匹配的 TensorRT 版本。確保選擇與你的 CUDA 驅動版本兼容的 TensorRT 版本。例如，如果你使用的是 CUDA 11.x，則選擇對應的 TensorRT 版本。

安裝 TensorRT
下載後，按照以下步驟進行安裝：

Windows 上的安裝步驟：
解壓縮 TensorRT 壓縮包：
將下載的壓縮包解壓縮到你希望的目錄中。例如，解壓到 C:\TensorRT。

設置環境變量：

打開“系統屬性”窗口（右鍵點擊“此電腦”，選擇“屬性”）。
點擊“高級系統設置”。
在“高級”標籤下，點擊“環境變量”。
在“系統變量”部分，找到 Path 變量並點擊“編輯”。
添加以下路徑到 Path 變量中：
plaintext
複製程式碼
C:\TensorRT\lib
C:\TensorRT\bin