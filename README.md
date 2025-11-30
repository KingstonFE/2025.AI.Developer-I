# 2025.AI.Developer-I
2025 AI Developer 實作考題 (I) 請依照下面虛擬情境的需求以及要求之技術，完成該情境需求之任務

## 背景
 基於資訊安全考量，我們希望避免使用者直接連接外部系統的 GPT，以免敏感資訊透過網路傳輸而造成資安風險。

## 目標
因此，需要建立一個 Private GPT 應用系統，此系統將作為桌面應用程式，提供使用者基礎的聊天對話功能。

## 技術要求
- LLM 架設方式：必須採用 Foundry Local 進行建置，確保模型與服務皆在本地環境運行，避免外部依賴。
- 應用程式型態：桌面應用程式，支援使用者直接操作並進行對話，請優先使用C# 語言開發，非必要請勿使用其他語言開發
- 比較三種模型Accuracy : 任意選擇Foundry Local內的三種模型，嘗試做三種模型的Accuracy分析比較

## 功能範疇：
- 提供基本的聊天對話能力。
- 確保所有資料處理與模型推論皆在本地完成，不經外部網路傳輸。

## Acceptance Criteria
- 依照HR指定時間完成，並再跟HR約第二次面談時間
- 分享自己Code到Github，並將Github的`Repository`給面試官，Repository須設定為公開


# 參考資訊
- Foundry Local : https://github.com/microsoft/Foundry-Local
- 請依照`背景`，發揮創意、設計解決方案
- 若時間不夠，請優先進行三種模型Accuracy比較
