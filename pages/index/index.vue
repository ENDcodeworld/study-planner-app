<template>
  <view class="container">
    <!-- 顶部用户信息 -->
    <view class="user-header">
      <view class="user-avatar">👩‍🎓</view>
      <view class="user-info">
        <text class="user-name">何峥源</text>
        <text class="user-meta">2025级 · 网新专业</text>
      </view>
      <view class="location-tag">📍 深圳</view>
    </view>

    <!-- 考研倒计时卡片 -->
    <view class="countdown-card">
      <view class="countdown-content">
        <text class="countdown-label">距离2029考研初试</text>
        <view class="countdown-days">
          <text class="days-num">{{ countdownDays }}</text>
          <text class="days-unit">天</text>
        </view>
        <text class="countdown-date">预计 2028年12月</text>
      </view>
    </view>

    <!-- 统计卡片 -->
    <view class="stats-grid">
      <view class="stat-item" @click="navigateTo('/pages/subjects/subjects')">
        <text class="stat-icon">📚</text>
        <text class="stat-value">{{ subjectsCount }}</text>
        <text class="stat-label">考研科目</text>
      </view>
      <view class="stat-item" @click="navigateTo('/pages/tasks/tasks')">
        <text class="stat-icon">📝</text>
        <text class="stat-value">{{ tasksCount }}</text>
        <text class="stat-label">待完成任务</text>
      </view>
      <view class="stat-item" @click="navigateTo('/pages/study/study')">
        <text class="stat-icon">⏰</text>
        <text class="stat-value">{{ todayMinutes }}</text>
        <text class="stat-label">今日分钟</text>
      </view>
      <view class="stat-item" @click="navigateTo('/pages/knowledge/knowledge')">
        <text class="stat-icon">🔄</text>
        <text class="stat-value">{{ reviewCount }}</text>
        <text class="stat-label">待复习</text>
      </view>
    </view>

    <!-- 今日课程 -->
    <view class="card" v-if="todayCourses.length > 0">
      <view class="card-header">
        <text class="card-title">📅 今日课程</text>
        <text class="card-more" @click="navigateTo('/pages/courses/courses')">查看全部</text>
      </view>
      <view class="course-list">
        <view class="course-item" v-for="c in todayCourses" :key="c.id">
          <view class="course-time">{{ c.time_slot || '--' }}</view>
          <view class="course-info">
            <text class="course-name">{{ c.name }}</text>
            <text class="course-meta">📍 {{ c.classroom || '-' }} | 👤 {{ c.teacher || '-' }}</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 今日任务 -->
    <view class="card">
      <view class="card-header">
        <text class="card-title">📋 今日任务</text>
        <text class="card-more" @click="navigateTo('/pages/tasks/tasks')">+ 添加</text>
      </view>
      <view class="task-list" v-if="todayTasks.length > 0">
        <view class="task-item" v-for="t in todayTasks.slice(0, 3)" :key="t.id">
          <checkbox :checked="t.status === 'done'" @click="toggleTask(t)" />
          <text :class="['task-title', { done: t.status === 'done' }]">{{ t.title }}</text>
        </view>
      </view>
      <view class="empty-state" v-else>暂无任务</view>
    </view>

    <!-- 科目进度 -->
    <view class="card">
      <view class="card-header">
        <text class="card-title">📈 科目进度</text>
        <text class="card-more" @click="navigateTo('/pages/subjects/subjects')">管理</text>
      </view>
      <view class="progress-list" v-if="subjects.length > 0">
        <view class="progress-item" v-for="s in subjects.slice(0, 3)" :key="s.id">
          <view class="progress-header">
            <text>{{ s.name }}</text>
            <text>{{ s.progress }}%</text>
          </view>
          <view class="progress-bar">
            <view class="progress-fill" :style="{ width: s.progress + '%' }"></view>
          </view>
        </view>
      </view>
      <view class="empty-state" v-else>暂无科目</view>
    </view>

    <!-- 学术研究 -->
    <view class="card" v-if="research.length > 0">
      <view class="card-header">
        <text class="card-title">🔬 学术研究</text>
        <text class="card-more" @click="navigateTo('/pages/research/research')">查看</text>
      </view>
      <view class="research-list">
        <view class="research-item" v-for="r in research" :key="r.id">
          <view class="research-info">
            <text class="research-name">{{ r.name }}</text>
            <view class="research-status" :class="r.status">{{ r.status }}</view>
          </view>
          <view class="research-progress">
            <view class="progress-bar small">
              <view class="progress-fill" :style="{ width: r.progress + '%' }"></view>
            </view>
            <text class="progress-text">{{ r.progress }}%</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 近期日程 -->
    <view class="card" v-if="schedules.length > 0">
      <view class="card-header">
        <text class="card-title">📆 近期日程</text>
        <text class="card-more" @click="navigateTo('/pages/schedule/schedule')">校历</text>
      </view>
      <view class="schedule-list">
        <view class="schedule-item" v-for="s in schedules" :key="s.id">
          <text class="schedule-date">{{ s.start_date }}</text>
          <text class="schedule-title">{{ s.title }}</text>
        </view>
      </view>
    </view>

    <!-- 底部导航占位 -->
    <view class="tabbar-placeholder"></view>
  </view>
</template>

<script>
const API_BASE = 'http://localhost:5001/api';

export default {
  data() {
    return {
      countdownDays: 0,
      subjectsCount: 0,
      tasksCount: 0,
      todayMinutes: 0,
      reviewCount: 0,
      todayCourses: [],
      todayTasks: [],
      subjects: [],
      research: [],
      schedules: []
    }
  },
  onLoad() {
    this.loadDashboard();
  },
  onShow() {
    this.loadDashboard();
  },
  methods: {
    navigateTo(url) {
      uni.navigateTo({ url });
    },
    async loadDashboard() {
      // 计算考研倒计时
      const examDate = new Date('2028-12-01');
      const now = new Date();
      this.countdownDays = Math.ceil((examDate - now) / (1000 * 60 * 60 * 24));

      // 加载API数据
      try {
        const res = await uni.request({
          url: API_BASE + '/dashboard',
          method: 'GET',
          timeout: 5000
        });
        if (res.statusCode === 200 && res.data.status === 'success') {
          const data = res.data.data;
          this.subjectsCount = data.subjects?.length || 0;
          this.tasksCount = data.today_tasks?.filter(t => t.status !== 'done').length || 0;
          this.todayMinutes = data.today_study || 0;
          this.reviewCount = data.review_points?.length || 0;
          this.todayCourses = data.courses || [];
          this.todayTasks = data.today_tasks || [];
          this.subjects = data.subjects || [];
          this.research = data.research || [];
          this.schedules = data.schedules || [];
        }
      } catch (e) {
        console.log('API连接失败，使用本地数据');
        // 离线模式显示默认数据
        this.subjects = [
          { id: 1, name: '政治', progress: 0 },
          { id: 2, name: '英语', progress: 0 },
          { id: 3, name: '专业课', progress: 0 }
        ];
        this.research = [
          { id: 1, name: 'CBAM新能源汽车出口', status: '进行中', progress: 30 },
          { id: 2, name: '物联网智能猫舍', status: '进行中', progress: 20 },
          { id: 3, name: 'SSM酒店管理', status: '计划中', progress: 0 }
        ];
        this.schedules = [
          { id: 1, start_date: '2025-07-12', title: '暑假开始' },
          { id: 2, start_date: '2025-08-30', title: '返校' }
        ];
      }
    },
    async toggleTask(task) {
      const newStatus = task.status === 'done' ? 'pending' : 'done';
      try {
        await uni.request({
          url: API_BASE + '/tasks',
          method: 'PUT',
          data: { id: task.id, status: newStatus }
        });
        task.status = newStatus;
      } catch (e) {
        console.log('更新失败');
      }
    }
  }
}
</script>

<style>
page {
  background: #f5f5f5;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.container {
  padding: 20rpx;
  padding-bottom: 120rpx;
}

/* 用户头部 */
.user-header {
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 30rpx;
  border-radius: 20rpx;
  margin-bottom: 20rpx;
  color: white;
}

.user-avatar {
  font-size: 80rpx;
  margin-right: 20rpx;
}

.user-info {
  flex: 1;
}

.user-name {
  display: block;
  font-size: 36rpx;
  font-weight: 700;
}

.user-meta {
  display: block;
  font-size: 24rpx;
  opacity: 0.9;
  margin-top: 5rpx;
}

.location-tag {
  background: rgba(255,255,255,0.2);
  padding: 8rpx 20rpx;
  border-radius: 20rpx;
  font-size: 24rpx;
}

/* 倒计时卡片 */
.countdown-card {
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
  border-radius: 20rpx;
  padding: 40rpx;
  text-align: center;
  color: white;
  margin-bottom: 20rpx;
}

.countdown-label {
  font-size: 28rpx;
  opacity: 0.9;
}

.countdown-days {
  display: flex;
  justify-content: center;
  align-items: baseline;
  margin: 15rpx 0;
}

.days-num {
  font-size: 100rpx;
  font-weight: 700;
}

.days-unit {
  font-size: 36rpx;
  margin-left: 10rpx;
}

.countdown-date {
  font-size: 24rpx;
  opacity: 0.8;
}

/* 统计网格 */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15rpx;
  margin-bottom: 20rpx;
}

.stat-item {
  background: white;
  border-radius: 16rpx;
  padding: 25rpx 15rpx;
  text-align: center;
}

.stat-icon {
  font-size: 40rpx;
  display: block;
  margin-bottom: 10rpx;
}

.stat-value {
  display: block;
  font-size: 36rpx;
  font-weight: 700;
  color: #333;
}

.stat-label {
  display: block;
  font-size: 22rpx;
  color: #999;
  margin-top: 5rpx;
}

/* 卡片 */
.card {
  background: white;
  border-radius: 20rpx;
  padding: 25rpx;
  margin-bottom: 20rpx;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}

.card-title {
  font-size: 32rpx;
  font-weight: 600;
}

.card-more {
  font-size: 24rpx;
  color: #6366f1;
}

/* 课程列表 */
.course-list {
  display: flex;
  flex-direction: column;
  gap: 15rpx;
}

.course-item {
  display: flex;
  align-items: center;
  gap: 20rpx;
  padding: 15rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.course-time {
  font-size: 28rpx;
  font-weight: 600;
  color: #6366f1;
  min-width: 100rpx;
}

.course-name {
  display: block;
  font-weight: 600;
}

.course-meta {
  display: block;
  font-size: 24rpx;
  color: #999;
  margin-top: 5rpx;
}

/* 任务列表 */
.task-list {
  display: flex;
  flex-direction: column;
  gap: 15rpx;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 15rpx;
  padding: 15rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.task-title {
  font-size: 28rpx;
}

.task-title.done {
  text-decoration: line-through;
  color: #999;
}

/* 进度列表 */
.progress-list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.progress-item {
  padding: 15rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.progress-header {
  display: flex;
  justify-content: space-between;
  font-size: 28rpx;
  margin-bottom: 10rpx;
}

.progress-bar {
  height: 12rpx;
  background: #eee;
  border-radius: 6rpx;
  overflow: hidden;
}

.progress-bar.small {
  height: 8rpx;
  width: 150rpx;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #6366f1, #818cf8);
  border-radius: 6rpx;
}

/* 研究列表 */
.research-list {
  display: flex;
  flex-direction: column;
  gap: 15rpx;
}

.research-item {
  padding: 15rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.research-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10rpx;
}

.research-name {
  font-weight: 600;
}

.research-status {
  padding: 4rpx 16rpx;
  border-radius: 15rpx;
  font-size: 22rpx;
  background: #d1fae5;
  color: #065f46;
}

.research-progress {
  display: flex;
  align-items: center;
  gap: 15rpx;
}

.progress-text {
  font-size: 24rpx;
  color: #999;
}

/* 日程列表 */
.schedule-list {
  display: flex;
  flex-direction: column;
  gap: 15rpx;
}

.schedule-item {
  display: flex;
  align-items: center;
  gap: 20rpx;
  padding: 15rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.schedule-date {
  font-weight: 600;
  color: #6366f1;
  font-size: 26rpx;
}

.schedule-title {
  flex: 1;
}

/* 空状态 */
.empty-state {
  text-align: center;
  padding: 40rpx;
  color: #999;
  font-size: 28rpx;
}

/* 底部占位 */
.tabbar-placeholder {
  height: 100rpx;
}
</style>
