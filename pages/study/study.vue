<template>
  <view class="container">
    <!-- 统计卡片 -->
    <view class="stats-grid">
      <view class="stat-item">
        <text class="stat-icon">📊</text>
        <text class="stat-value">{{ (totalHours).toFixed(1) }}</text>
        <text class="stat-label">总学习(h)</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">📅</text>
        <text class="stat-value">{{ daysCount }}</text>
        <text class="stat-label">学习天数</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">⚡</text>
        <text class="stat-value">{{ avgEfficiency }}</text>
        <text class="stat-label">平均效率</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">📈</text>
        <text class="stat-value">{{ avgDaily }}</text>
        <text class="stat-label">日均(分钟)</text>
      </view>
    </view>

    <!-- 学习记录 -->
    <view class="card">
      <view class="card-header">
        <text class="card-title">⏱️ 学习记录</text>
        <text class="add-btn" @click="showAdd = true">+ 记录</text>
      </view>
      
      <view class="records-list">
        <view class="record-item" v-for="r in records" :key="r.id">
          <view class="record-date">{{ r.date }}</view>
          <view class="record-info">
            <text class="record-subject">{{ r.subject || '通用' }}</text>
            <text class="record-content">{{ r.content || '无备注' }}</text>
          </view>
          <view class="record-stats">
            <text class="duration">⏱️ {{ r.duration_minutes }}分钟</text>
            <text class="efficiency">{{ '⭐'.repeat(r.efficiency) }}</text>
          </view>
        </view>
        
        <view class="empty-state" v-if="records.length === 0">
          暂无学习记录，点击上方按钮记录
        </view>
      </view>
    </view>

    <!-- 添加弹窗 -->
    <view class="modal" v-if="showAdd" @click="showAdd = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">记录学习</text>
        <view class="form-row">
          <picker class="half" mode="date" @change="e => newRecord.date = e.detail.value">
            <view class="picker">日期: {{ newRecord.date || '选择' }}</view>
          </picker>
          <input class="input half" v-model="newRecord.subject" placeholder="科目" />
        </view>
        <input class="input" type="number" v-model="newRecord.duration_minutes" placeholder="学习时长(分钟)" />
        <picker :range="[1,2,3,4,5]" @change="e => newRecord.efficiency = [1,2,3,4,5][e.detail.value]">
          <view class="picker">效率: {{ '⭐'.repeat(newRecord.efficiency) }}</view>
        </picker>
        <textarea class="textarea" v-model="newRecord.content" placeholder="学习内容..." />
        <view class="modal-btns">
          <button class="btn cancel" @click="showAdd = false">取消</button>
          <button class="btn confirm" @click="addRecord">保存</button>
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
      records: [],
      totalHours: 0,
      daysCount: 0,
      avgEfficiency: 0,
      avgDaily: 0,
      showAdd: false,
      newRecord: {
        date: new Date().toISOString().split('T')[0],
        subject: '',
        duration_minutes: 60,
        efficiency: 3,
        content: ''
      }
    }
  },
  onLoad() { this.loadRecords(); },
  methods: {
    async loadRecords() {
      try {
        const res = await uni.request({ url: API_BASE + '/study-records?days=30' });
        if (res.statusCode === 200 && res.data.status === 'success') {
          this.records = res.data.data || [];
          const stats = res.data.stats || {};
          this.totalHours = (stats.total_minutes || 0) / 60;
          this.daysCount = stats.days_count || 0;
          this.avgEfficiency = stats.avg_efficiency || 0;
          this.avgDaily = this.daysCount > 0 ? Math.round((stats.total_minutes || 0) / this.daysCount) : 0;
        }
      } catch (e) { this.records = []; }
    },
    async addRecord() {
      if (!this.newRecord.subject) return;
      try {
        await uni.request({ url: API_BASE + '/study-records', method: 'POST', data: this.newRecord });
        this.showAdd = false;
        this.loadRecords();
      } catch (e) {}
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15rpx; margin-bottom: 20rpx; }
.stat-item { background: white; border-radius: 16rpx; padding: 25rpx 15rpx; text-align: center; }
.stat-icon { font-size: 36rpx; display: block; margin-bottom: 10rpx; }
.stat-value { display: block; font-size: 32rpx; font-weight: 700; color: #333; }
.stat-label { display: block; font-size: 20rpx; color: #999; margin-top: 5rpx; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; margin-bottom: 20rpx; }
.card-header { display: flex; justify-content: space-between; margin-bottom: 20rpx; }
.card-title { font-size: 32rpx; font-weight: 600; }
.add-btn { color: #6366f1; font-size: 28rpx; }

.records-list { display: flex; flex-direction: column; gap: 15rpx; }

.record-item {
  display: flex;
  gap: 15rpx;
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
}

.record-date {
  writing-mode: vertical-rl;
  font-weight: 700;
  color: #6366f1;
  padding: 10rpx;
  background: rgba(99, 102, 241, 0.1);
  border-radius: 8rpx;
  font-size: 24rpx;
}

.record-info { flex: 1; }
.record-subject {
  display: inline-block;
  padding: 4rpx 16rpx;
  background: #6366f1;
  color: white;
  border-radius: 20rpx;
  font-size: 22rpx;
  margin-bottom: 8rpx;
}
.record-content { display: block; font-size: 24rpx; color: #666; }

.record-stats { text-align: right; }
.duration { display: block; font-size: 28rpx; font-weight: 600; }
.efficiency { display: block; font-size: 22rpx; color: #f59e0b; margin-top: 5rpx; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 999; }
.modal-content { width: 90%; background: white; border-radius: 20rpx; padding: 30rpx; }
.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 25rpx; }
.input { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; }
.textarea { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; height: 120rpx; }
.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.half { flex: 1; }
.picker { padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; font-size: 28rpx; margin-bottom: 15rpx; }
.modal-btns { display: flex; gap: 15rpx; margin-top: 25rpx; }
.btn { flex: 1; padding: 20rpx; border-radius: 10rpx; font-size: 30rpx; text-align: center; }
.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }
</style>
