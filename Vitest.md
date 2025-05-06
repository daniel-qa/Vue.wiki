# Vitest

# Vitest 測試框架使用指南

## 1. Vitest 說明

- **Vitest** 是一個快速且輕量的 JavaScript 測試框架，專為現代前端開發環境設計，特別是配合 Vue 3、React 等框架使用。它的設計理念是專注於性能和易用性，並且具有高度的並行測試執行能力。

- **主要特點**：
  - **快速執行**：使用 Vite 作為基礎，加速測試運行。
  - **開箱即用**：自動識別測試環境，並支援 ES 模組。
  - **內建模擬 (mock)**、**間諜 (spy)**、**快照測試**等功能，讓測試更加簡便。
  - 與 Vue 3、React 等框架兼容，並支持 TypeScript。

---

## 2. 簡單範例

```js
// Counter.test.js
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import Counter from '../src/components/Counter.vue'

describe('Counter.vue', () => {
  it('初始顯示為 0', () => {
    const wrapper = mount(Counter)
    expect(wrapper.text()).toContain('Count is: 0')
  })

  it('點擊後應為 1', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
    expect(wrapper.text()).toContain('Count is: 1')
  })
})

