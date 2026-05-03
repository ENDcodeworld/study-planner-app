<template>
  <view class="container">
    <!-- 倒计时卡片 -->
    <view class="countdown-cards">
      <view class="countdown-card exam">
        <text class="countdown-icon">🎓</text>
        <view class="countdown-info">
          <text class="countdown-label">距离考研初试</text>
          <text class="countdown-days">{{ examCountdown }}</text>
          <text class="countdown-date">2028年12月</text>
        </view>
      </view>
      <view class="countdown-card summer">
        <text class="countdown-icon">🏖️</text>
        <view class="countdown-info">
          <text class="countdown-label">距离暑假</text>
          <text class="countdown-days">{{ summerCountdown }}</text>
          <text class="countdown-date">2025年7月12日</text>
        </view>
      </view>
      <view class="countdown-card return">
        <text class="countdown-icon">🏫</text>
        <view class="countdown-info">
          <text class="countdown-label">距离返校</text>
          <text class="countdown-days">{{ returnCountdown }}</text>
          <text class="countdown-date">8月30-31日</text>
        </view>
      </view>
    </view>

    <!-- 时间线 -->
    <view class="card">
      <text class="card-title">⏰ 重要时间节点</text>
      <view class="timeline">
        <view class="timeline-item">
          <view class="timeline-date">2025-07-12</view>
          <view class="timeline-content">
            <text class="timeline-title">暑假开始</text>
            <text class="timeline-desc">学期结束，开始暑假</text>
          </view>
          <view class="timeline-status past">已完成</view>
        </view>
        <view class="timeline-item">
          <view class="timeline-date">2025-08-30</view>
          <view class="timeline-content">
            <text class="timeline-title">返校报到</text>
            <text class="timeline-desc">8月30-31日返校</text>
          </view>
          <view class="timeline-status future">即将到来</view>
        </view>
        <view class="timeline-item">
          <view class="timeline-date">2025-09-01</view>
          <view class="timeline-content">
            <text class="timeline-title">新学期上课</text>
            <text class="timeline-desc">2025-2026学年第一学期</text>
          </view>
          <view class="timeline-status future">计划中</view>
        </view>
        <view class="timeline-item">
          <view class="timeline-date">2026-01-15</view>
          <view class="timeline-content">
            <text class="timeline-title">第一学期结束</text>
            <text class="timeline-desc">预计期末考试周</text>
          </view>
          <view class="timeline-status future">计划中</view>
        </view>
        <view class="timeline-item">
          <view class="timeline-date">2028-12</view>
          <view class="timeline-content">
            <text class="timeline-title">🎓 考研初试</text>
            <text class="timeline-desc">网络与新媒体研究生入学考试</text>
          </view>
          <view class="timeline-status考研">考研目标</view>
        </view>
      </view>
    </view>

    <!-- 日程列表 -->
    <view class="card">
      <view class="card-header">
        <text class="card-title">📋 日程安排</text>
        <text class="add-btn" @click="showAdd = true">+ 添加</text>
      </view>
      <view class="schedule-list">
        <view class="schedule-item" :class="s.event_type" v-for="s in schedules" :key="s.id">
          <text class="schedule-icon">{{ getIcon(s.event_type) }}</text>
          <view class="schedule-info">
            <text class="schedule-title">{{ s.title }}</text>
            <view class="schedule-meta">
              <text>{{ s.start_date }}{{ s.end_date && s.end_date !== s.start_date ? ' - ' + s.end_date : '' }}</text>
              <text class="type-badge">{{ getTypeName(s.event_type) }}</text>
            </view>
          </view>
        </view>
        <view class="empty-state" v-if="schedules.length === 0">
          暂无日程，点击添加
        </view>
      </view>
    </view>

    <!-- 添加弹窗 -->
    <view class="modal" v-if="showAdd" @click="showAdd = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">添加日程</text>
        <input class="input" v-model="newSchedule.title" placeholder="事件标题" />
        <view class="form-row">
          <picker class="half" :range="['holiday', 'exam', 'semester', 'other']" @change="e => newSchedule.event_type = ['holiday', 'exam', 'semester', 'other'][e.detail.value]">
            <view class="picker">类型: {{ getTypeName(newSchedule.event_type) }}</view>
          </picker>
          <picker class="half" mode="date" @change="e => newSchedule.start_date = e.detail.value">
            <view class="picker">开始: {{ newSchedule.start_date || '选择' }}</view>
          </picker>
        </view>
        <view class="modal-btns">
          <button class="btn cancel" @click="showAdd = false">取消</button>
          <button class="btn confirm" @click="addSchedule">保存</button>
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
      schedules: [],
      examCountdown: 0,
      summerCountdown: 0,
      returnCountdown: 0,
      showAdd: false,
      newSchedule: { title: '', event_type: 'other', start_date: '' }
    }
  },
  onLoad() {
    this.calculateCountdowns();
    this.loadSchedules();
  },
  methods: {
    calculateCountdowns() {
      const now = new Date();
      const examDate = new Date('2028-12-01');
      const summerDate = new Date('2025-07-12');
      const returnDate = new Date('2025-08-30');
      
      this.examCountdown = Math.ceil((examDate - now) / (1000 * 60 * 60 * 24));
      this.summerCountdown = Math.ceil((summerDate - now) / (1000 * 60 * 60 * 24));
      this.returnCountdown = Math.ceil((returnDate - now) / (1000 * 60 * 60 * 24));
    },
    async loadSchedules() {
      try {
        const res = await uni.request({ url: API_BASE + '/schedules' });
        if (res.statusCode === 200) this.schedules = res.data.data || [];
      } catch (e) {
        this.schedules = [
          { id: 1, title: '暑假开始', event_type: 'holiday', start_date: '2025-07-12' },
          { id: 2, title: '返校报到', event_type: 'semester', start_date: '2025-08-30' },
          { id: 3, title: '新学期上课', event_type: 'semester', start_date: '2025-09-01' },
          { id: 4, title: '2029考研初试', event_type: 'exam', start_date: '2028-12-01' }
        ];
      }
    },
    getIcon(type) {
      return { holiday: '🏖️', exam: '📝', semester: '📅', other: '📌' }[type] || '📌';
    },
    getTypeName(type) {
      return { holiday: '假期', exam: '考试', semester: '学期', other: '其他' }[type] || '其他';
    },
    async addSchedule() {
      if (!this.newSchedule.title) return;
      try {
        await uni.request({ url: API_BASE + '/schedules', method: 'POST', data: this.newSchedule });
        this.showAdd = false;
        this.newSchedule = { title: '', event_type: 'other', start_date: '' };
        this.loadSchedules();
      } catch (e) {}
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.countdown-cards { display: flex; flex-direction: column; gap: 15rpx; margin-bottom: 20rpx; }
.countdown-card {
  display: flex;
  align-items: center;
  gap: 20rpx;
  padding: 25rpx;
  border-radius: 16rpx;
  color: white;
}
.countdown-card.exam { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
.countdown-card.summer { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
.countdown-card.return { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
.countdown-icon { font-size: 60rpx; }
.countdown-label { display: block; font-size: 24rpx; opacity: 0.9; }
.countdown-days { display: block; font-size: 50rpx; font-weight: 700; line-height: 1.2; }
.countdown-date { display: block; font-size: 24rpx; opacity: 0.8; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; margin-bottom: 20rpx; }
.card-header { display: flex; justify-content: space-between; margin-bottom: 20rpx; }
.card-title { font-size: 32rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }
.add-btn { color: #6366f1; font-size: 28rpx; }

.timeline { position: relative; padding-left: 30rpx; }
.timeline::before {
  content: '';
  position: absolute;
  left: 10rpx;
  top: 0;
  bottom: 0;
  width: 4rpx;
  background: #eee;
}

.timeline-item {
  position: relative;
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  margin-bottom: 15rpx;
}
.timeline-item::before {
  content: '';
  position: absolute;
  left: -24rpx;
  top: 25rpx;
  width: 16rpx;
  height: 16rpx;
  background: white;
  border: 4rpx solid #6366f1;
  border-radius: 50%;
}

.timeline-date { font-size: 24rpx; color: #6366f1; font-weight: 600; margin-bottom: 8rpx; }
.timeline-title { display: block; font-weight: 600; margin-bottom: 5rpx; }
.timeline-desc { display: block; font-size: 24rpx; color: #666; }

.timeline-status {
  position: absolute;
  right: 20rpx;
  top: 50%;
  transform: translateY(-50%);
  padding: 6rpx 16rpx;
  border-radius: 20rpx;
  font-size: 22rpx;
}
.timeline-status.past { background: #d1fae5; color: #065f46; }
.timeline-status.future { background: #fef3c7; color: #92400e; }
.timeline-status.考研 { background: linear-gradient(135deg, #667eea, #764ba2); color: white; font-weight: 600; }

.schedule-list { display: flex; flex-direction: column; gap: 15rpx; }
.schedule-item {
  display: flex;
  align-items: center;
  gap: 15rpx;
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  border-left: 6rpx solid #ccc;
}
.schedule-item.holiday { border-left-color: #f59e0b; }
.schedule-item.exam { border-left-color: #ef4444; }
.schedule-item.semester { border-left-color: #10b981; }
.schedule-icon { font-size: 40rpx; }
.schedule-info { flex: 1; }
.schedule-title { display: block; font-weight: 600; margin-bottom: 8rpx; }
.schedule-meta { display: flex; align-items: center; gap: 15rpx; font-size: 24rpx; color: #666; }
.type-badge { padding: 4rpx 16rpx; background: #6366f1; color: white; border-radius: 15rpx; font-size: 22rpx; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 999; }
.modal-content { width: 90%; background: white; border-radius: 20rpx; padding: 30rpx; }
.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 25rpx; }
.input { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; }
.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.half { flex: 1; }
.picker { padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; font-size: 28rpx; }
.modal-btns { display: flex; gap: 15rpx; margin-top: 25rpx; }
.btn { flex: 1; padding: 20rpx; border-radius: 10rpx; font-size: 30rpx; text-align: center; }
.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }
</style>
