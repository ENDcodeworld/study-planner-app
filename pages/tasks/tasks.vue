<template>
  <view class="container">
    <!-- 筛选标签 -->
    <view class="filter-tabs">
      <view class="tab" :class="{ active: filter === 'all' }" @click="filter = 'all'">全部</view>
      <view class="tab" :class="{ active: filter === 'pending' }" @click="filter = 'pending'">待完成</view>
      <view class="tab" :class="{ active: filter === 'doing' }" @click="filter = 'doing'">进行中</view>
      <view class="tab" :class="{ active: filter === 'done' }" @click="filter = 'done'">已完成</view>
    </view>

    <!-- 统计 -->
    <view class="stats-row">
      <view class="stat-item">
        <text class="num">{{ tasks.length }}</text>
        <text class="label">总计</text>
      </view>
      <view class="stat-item">
        <text class="num text-success">{{ doneCount }}</text>
        <text class="label">已完成</text>
      </view>
      <view class="stat-item">
        <text class="num text-warning">{{ pendingCount }}</text>
        <text class="label">待完成</text>
      </view>
      <view class="stat-item">
        <text class="num text-danger">{{ overdueCount }}</text>
        <text class="label">已逾期</text>
      </view>
    </view>

    <!-- 任务列表 -->
    <view class="card">
      <view class="tasks-list">
        <view class="task-item" :class="[t.status, { overdue: t.is_overdue }]" v-for="t in filteredTasks" :key="t.id">
          <checkbox :checked="t.status === 'done'" @click="toggleTask(t)" />
          <view class="task-info">
            <text class="task-title" :class="{ done: t.status === 'done' }">{{ t.title }}</text>
            <view class="task-meta">
              <text>{{ t.subject || '通用' }}</text>
              <text v-if="t.deadline">📅 {{ t.deadline }}</text>
              <text v-if="t.duration_minutes">⏱️ {{ t.duration_minutes }}分钟</text>
            </view>
          </view>
          <text class="task-delete" @click="deleteTask(t)">🗑️</text>
        </view>
        
        <view class="empty-state" v-if="filteredTasks.length === 0">
          暂无任务
        </view>
      </view>
      
      <button class="add-btn" @click="showAdd = true">+ 新建任务</button>
    </view>

    <!-- 添加弹窗 -->
    <view class="modal" v-if="showAdd" @click="showAdd = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">新建任务</text>
        <input class="input" v-model="newTask.title" placeholder="任务标题" />
        <view class="form-row">
          <input class="input half" v-model="newTask.subject" placeholder="科目" />
          <picker class="half" :range="['exercise', 'video', 'paper', 'review']" :value="taskTypes.indexOf(newTask.task_type)" @change="e => newTask.task_type = ['exercise', 'video', 'paper', 'review'][e.detail.value]">
            <view class="picker">类型: {{ newTask.task_type }}</view>
          </picker>
        </view>
        <view class="form-row">
          <picker class="half" mode="date" @change="e => newTask.deadline = e.detail.value">
            <view class="picker">截止: {{ newTask.deadline || '选择日期' }}</view>
          </picker>
          <input class="input half" type="number" v-model="newTask.duration_minutes" placeholder="时长(分钟)" />
        </view>
        <picker :range="['🔴 紧急', '🟠 高', '🟡 中', '🟢 低']" :value="newTask.priority - 1" @change="e => newTask.priority = e.detail.value + 1">
          <view class="picker full">优先级: {{ ['🔴 紧急', '🟠 高', '🟡 中', '🟢 低'][newTask.priority - 1] }}</view>
        </picker>
        <view class="modal-btns">
          <button class="btn cancel" @click="showAdd = false">取消</button>
          <button class="btn confirm" @click="addTask">添加</button>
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
      tasks: [],
      filter: 'all',
      showAdd: false,
      taskTypes: ['exercise', 'video', 'paper', 'review'],
      newTask: { title: '', subject: '', task_type: 'exercise', deadline: '', duration_minutes: 60, priority: 3 }
    }
  },
  computed: {
    filteredTasks() {
      if (this.filter === 'all') return this.tasks;
      return this.tasks.filter(t => t.status === this.filter);
    },
    doneCount() { return this.tasks.filter(t => t.status === 'done').length; },
    pendingCount() { return this.tasks.filter(t => t.status !== 'done').length; },
    overdueCount() { return this.tasks.filter(t => t.is_overdue).length; }
  },
  onLoad() { this.loadTasks(); },
  methods: {
    async loadTasks() {
      try {
        const res = await uni.request({ url: API_BASE + '/tasks' });
        if (res.statusCode === 200) this.tasks = res.data.data || [];
      } catch (e) { this.tasks = []; }
    },
    async toggleTask(task) {
      const newStatus = task.status === 'done' ? 'pending' : 'done';
      try {
        await uni.request({ url: API_BASE + '/tasks', method: 'PUT', data: { id: task.id, status: newStatus } });
        task.status = newStatus;
      } catch (e) { task.status = newStatus; }
    },
    async deleteTask(task) {
      uni.showModal({
        title: '确认删除',
        content: '删除此任务？',
        success: async (res) => {
          if (res.confirm) {
            try {
              await uni.request({ url: API_BASE + '/tasks?id=' + task.id, method: 'DELETE' });
            } catch (e) {}
            this.loadTasks();
          }
        }
      });
    },
    async addTask() {
      if (!this.newTask.title) return;
      try {
        await uni.request({ url: API_BASE + '/tasks', method: 'POST', data: this.newTask });
        this.showAdd = false;
        this.newTask = { title: '', subject: '', task_type: 'exercise', deadline: '', duration_minutes: 60, priority: 3 };
        this.loadTasks();
      } catch (e) {}
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.filter-tabs { display: flex; gap: 10rpx; margin-bottom: 20rpx; }
.tab { flex: 1; padding: 15rpx; background: white; border-radius: 10rpx; text-align: center; font-size: 26rpx; color: #666; }
.tab.active { background: #6366f1; color: white; }

.stats-row { display: flex; justify-content: space-around; background: white; padding: 25rpx; border-radius: 16rpx; margin-bottom: 20rpx; }
.stat-item { text-align: center; }
.stat-item .num { display: block; font-size: 36rpx; font-weight: 700; }
.stat-item .label { font-size: 22rpx; color: #999; }
.text-success { color: #10b981 !important; }
.text-warning { color: #f59e0b !important; }
.text-danger { color: #ef4444 !important; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; }
.tasks-list { margin-bottom: 20rpx; }

.task-item {
  display: flex;
  align-items: center;
  gap: 15rpx;
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  margin-bottom: 10rpx;
}
.task-item.done { opacity: 0.6; }
.task-item.overdue { border-left: 6rpx solid #ef4444; }

.task-info { flex: 1; }
.task-title { display: block; font-size: 28rpx; font-weight: 600; }
.task-title.done { text-decoration: line-through; color: #999; }
.task-meta { display: flex; gap: 15rpx; font-size: 22rpx; color: #999; margin-top: 8rpx; flex-wrap: wrap; }
.task-delete { padding: 10rpx; font-size: 32rpx; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.add-btn { width: 100%; padding: 25rpx; background: #6366f1; color: white; border-radius: 12rpx; font-size: 30rpx; }

.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 999; }
.modal-content { width: 90%; background: white; border-radius: 20rpx; padding: 30rpx; }
.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 25rpx; }
.input { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; }
.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.half { flex: 1; }
.picker { padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; font-size: 28rpx; }
.full { width: 100%; margin-bottom: 15rpx; }
.modal-btns { display: flex; gap: 15rpx; margin-top: 25rpx; }
.btn { flex: 1; padding: 20rpx; border-radius: 10rpx; font-size: 30rpx; text-align: center; }
.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }
</style>
