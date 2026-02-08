# microCT Image Processing Project

## 系統環境
- 硬體: MacBook Pro, Apple Silicon M3 Pro, 18GB Unified Memory
- 軟體: MATLAB R2025b
- 限制: CPU ONLY（無 CUDA/GPU 加速），記憶體上限 18GB

## 專案概述
Micro-CT 影像處理程式集，分析小鼠腫瘤體積和 CT 掃描資料。
解析度 35μm，輸入格式 8-bit BMP 或 16-bit TIFF。
單一 slice: 1000x1000 至 4000x4000，Z-stack 深度可變。

## 程式碼規範
- 所有註解使用繁體中文
- 技術名詞保持英文（Voxel, ROI, MPR, Threshold 等）
- 與使用者溝通使用繁體中文
- 任何操作前估算 RAM 用量，安全上限 12GB
- 超過 12GB 必須用 Block Processing 或 Chunking
- 禁止一次載入整個 Z-stack
- 迴圈優先用 parfor
- 大型 TIFF 用 Tiff library 而非 imread
- 每個迴圈必須有進度顯示（waitbar 或 fprintf）
- 穩定性優先，只做最小必要修改
- 修改前先說明改動範圍，等我確認才動手
- 不要用 GPU 相關函式（gpuArray, gather 等）

## 工作流程
每次修改遵守三階段：
1. Phase 1: 提出架構、估算記憶體和執行時間，等我確認
2. Phase 2: 確認後才寫程式碼，繁中註解
3. Phase 3: 提供測試建議
