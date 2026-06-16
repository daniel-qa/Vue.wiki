```
// 工具函式：Hex 編碼 HTML → 純文字
const hexToPlainText = (hex) => {
	if (!hex) return ''
	// Hex → UTF-8 bytes → 字串
	const bytes = new Uint8Array(hex.match(/.{1,2}/g).map(b => parseInt(b, 16)))
	const html = new TextDecoder('utf-8').decode(bytes)
	// 去除 HTML tag
	const doc = new DOMParser().parseFromString(html, 'text/html')
	return (doc.body.textContent || '').trim()
}

// 題幹（Hex → 純文字）
const question = hexToPlainText(this.questionInfo.question)
```