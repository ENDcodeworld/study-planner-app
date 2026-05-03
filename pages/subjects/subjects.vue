<template>
  <view class="container">
    <view class="card">
      <view class="card-header">
        <text class="card-title">📖 科目管理</text>
        <text class="add-btn" @click="showAdd = true">+ 添加</text>
      </view>
      
      <view class="subjects-list">
        <view class="subject-item" v-for="s in subjects" :key="s.id">
          <view class="subject-header">
            <view class="subject-info">
              <text class="subject-name">{{ s.name }}</text>
              <text class="subject-category">{{ s.category || '专业课' }}</text>
            </view>
            <view class="priority-badge" :class="'p' + s.priority">P{{ s.priority }}</view>
          </view>
          <view class="progress-bar">
            <view class="progress-fill" :style="{ width: s.progress + '%' }"></view>
          </view>
          <view class="subject-stats">
            <text>目标: {{ s.target_score }}分</text>
            <text>当前: {{ s.current_score }}分</text>
            <text>进度: {{ s.progress }}%</text>
          </view>
        </view>
        
        <view class="empty-state" v-if="subjects.length === 0">
          暂无科目，点击添加
        </view>
      </view>
    </view>

    <!-- 添加弹窗 -->
    <view class="modal" v-if="showAdd" @click="showAdd = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">添加科目</text>
        <input class="input" v-model="newSubject.name" placeholder="科目名称" />
        <view class="form-row">
          <picker :range="['公共课', '专业课', '选修']" @change="e => newSubject.category = ['公共课', '专业课', '选修'][e.detail.value]">
            <view class="picker">类别: {{ newSubject.category || '选择' }}</view>
          </picker>
          <picker :range="[1,2,3,4,5]" @change="e => newSubject.priority = [1,2,3,4,5][e.detail.value]">
            <view class="picker">优先级: {{ newSubject.priority }}</view>
          </picker>
        </view>
        <input class="input" type="number" v-model="newSubject.target_score" placeholder="目标分数" />
        <view class="modal-btns">
          <button class="btn cancel" @click="showAdd = false">取消</button>
          <button class="btn confirm" @click="addSubject">保存</button>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
const API_BASE = 'http://localhost:5001/api';

export default {
  data() {
    return {
      subjects: [],
      showAdd: false,
      newSubject: { name: '', category: '专业课', priority: 3, target_score: 70 }
    }
  },
  onLoad() {
    this.loadSubjects();
  },
  methods: {
    async loadSubjects() {
      try {
        const res = await uni.request({ url: API_BASE + '/subjects' });
        if (res.statusCode === 200) this.subjects = res.data.data || [];
      } catch (e) {
        this.subjects = [
          { id: 1, name: '政治', category: '公共课', priority: 2, target_score: 70, current_score: 0, progress: 0 },
          { id: 2, name: '英语', category: '公共课', priority: 3, target_score: 65, current_score: 0, progress: 0 },
          { id: 3, name: '专业课（网新）', category: '专业课', priority: 4, target_score: 80, current_score: 0, progress: 0 }
        ];
      }
    },
    async addSubject() {
      if (!this.newSubject.name) return;
      try {
        await uni.request({ url: API_BASE + '/subjects', method: 'POST', data: this.newSubject });
        this.showAdd = false;
        this.newSubject = { name: '', category: '专业课', priority: 3, target_score: 70 };
        this.loadSubjects();
      } catch (e) {}
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; margin-bottom: 20rpx; }
.card-header { display: flex; justify-content: space-between; margin-bottom: 20rpx; }
.card-title { font-size: 32rpx; font-weight: 600; }
.add-btn { color: #6366f1; font-size: 28rpx; }

.subject-item {
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  margin-bottom: 15rpx;
}

.subject-header { display: flex; justify-content: space-between; margin-bottom: 15rpx; }
.subject-name { font-size: 30rpx; font-weight: 600; }
.subject-category { font-size: 22rpx; color: #999; margin-left: 10rpx; }

.priority-badge {
  padding: 4rpx 15rpx;
  border-radius: 15rpx;
  font-size: 22rpx;
}
.priority-badge.p1 { background: #d1fae5; color: #065f46; }
.priority-badge.p2 { background: #fef3c7; color: #92400e; }
.priority-badge.p3 { background: #e0e7ff; color: #3730a3; }
.priority-badge.p4 { background: #fce7f3; color: #9d174d; }
.priority-badge.p5 { background: #fee2e2; color: #991b1b; }

.progress-bar { height: 12rpx; background: #eee; border-radius: 6rpx; overflow: hidden; margin-bottom: 10rpx; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #6366f1, #818cf8); }

.subject-stats { display: flex; justify-content: space-between; font-size: 24rpx; color: #666; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 999; }
.modal-content { width: 90%; background: white; border-radius: 20rpx; padding: 30rpx; }
.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 25rpx; }
.input { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; }
.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.picker { flex: 1; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; font-size: 28rpx; }
.modal-btns { display: flex; gap: 15rpx; margin-top: 25rpx; }
.btn { flex: 1; padding: 20rpx; border-radius: 10rpx; font-size: 30rpx; text-align: center; }
.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }
</style>
