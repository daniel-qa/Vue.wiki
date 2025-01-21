# School Picker

* SchoolPicker.vue
```
<template>
    <div v-if="activeIndex !== null" class="list2 parent">
        <!-- 搜尋框 -->
        <el-input v-model="searchQuery"
                  placeholder="搜尋子項目..."
                  size="medium"
                  clearable
                  class="child"
                  style="width: 90%; top: 5%;"></el-input>

        <!-- 学校列表 -->
        <div class="list child" style="height: 85%; top: 12%; width: 90%;">
            <div v-for="(subItem, subIndex) in filteredSubItems"
                 :key="subIndex"
                 :class="{'active': activeIndex2 === subIndex}"
                 class="list-item"
                 @click="setActive2(subIndex)">
                {{ subItem.name }} {{ subItem.tchCnt }} 人
                <el-button size="small"
                           @click.stop="addToColumn3(subItem)"
                           type="success">
                    加入
                </el-button>
            </div>
        </div>
    </div>
</template>

<script setup>
    import { ref, computed, defineProps } from "vue";

    // 父組件傳入的 props
    const props = defineProps({
        activeIndex: {
            type: Number,
            required: true
        },
        activeIndex2: {
            type: Number,
            required: true
        },
        searchQuery: {
            type: String,
            required: true
        },
        filteredSubItems: {
            type: Array,
            required: true
        },
        setActive2: {
            type: Function,
            required: true
        },
        addToColumn3: {
            type: Function,
            required: true
        }
    });
</script>

<style scoped>
    .list2 {
        width: 100%;
        height: 100%;
        border: 1px solid #ccc;
        padding: 10px;
    }

    .list-item {
        min-height: 50px;
        max-height: 100px;
        line-height: 50px;
        padding: 0 10px;
        cursor: pointer;
        transition: background-color 0.3s ease;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

        .list-item:hover {
            background-color: #f0f0f0;
        }

        .list-item.active {
            background-color: #409eff;
            color: white;
        }

    .child {
        position: absolute;
        top: 20px;
        left: 20px;
    }
</style>
```

* 載入組件

```
        <!-- 第二列：子级菜单 -->
        <el-col :span="8">

            <SchoolPicker :activeIndex="activeIndex"
                        :activeIndex2="activeIndex2"
                        :searchQuery="searchQuery"
                        :filteredSubItems="filteredSubItems"
                        :setActive2="setActive2"
                        :addToColumn3="addToColumn3" />
        </el-col>
```