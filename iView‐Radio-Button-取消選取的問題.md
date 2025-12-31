iView Radio 的「硬限制」你踩到了

官方行為（設計如此，不是你寫錯）

**Radio-group 一定會保證「永遠有一個值或空值」**

但 點擊已選中的 Radio，不會幫你清空

v-model 的更新時機 在 click 之後


**當 v-model 在 click 之後才更新時，你在 click handler 裡看到的值，一定是「舊的」。**

你現在踩到的 bug，99% 都是從這裡長出來的

**只要 v-model 是「click 之後才更新」，那就「不要在 click handler 裡處理狀態判斷」**
