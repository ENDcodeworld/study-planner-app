<template>
  <view class="container">
    <!-- 统计 -->
    <view class="stats-row">
      <view class="stat-item">
        <text class="stat-icon">📚</text>
        <text class="stat-value">{{ researchList.length }}</text>
        <text class="stat-label">研究方向</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">🚀</text>
        <text class="stat-value">{{ activeCount }}</text>
        <text class="stat-label">进行中</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">💼</text>
        <text class="stat-value">10万</text>
        <text class="stat-label">创业预算</text>
      </view>
      <view class="stat-item">
        <text class="stat-icon">🤖</text>
        <text class="stat-value">5060</text>
        <text class="stat-label">显卡</text>
      </view>
    </view>

    <!-- 研究方向 -->
    <view class="research-list">
      <view class="research-card" :style="{ background: colors[index % colors.length] }" v-for="(r, index) in researchList" :key="r.id">
        <view class="research-header">
          <text class="research-name">{{ r.name }}</text>
          <text class="status-badge" :class="r.status">{{ r.status }}</text>
        </view>
        <text class="research-desc">{{ r.description || '暂无描述' }}</text>
        <view class="research-progress">
          <view class="progress-info">
            <text>进度</text>
            <text>{{ r.progress }}%</text>
          </view>
          <view class="progress-bar">
            <view class="progress-fill" :style="{ width: r.progress + '%' }"></view>
          </view>
        </view>
        <view class="research-subjects">
          <text class="subject-tag" v-for="s in r.related_subjects" :key="s">{{ s }}</text>
        </view>
      </view>
      
      <view class="empty-state" v-if="researchList.length === 0">
        暂无研究方向
      </view>
    </view>

    <!-- 技术路线 -->
    <view class="card">
      <text class="card-title">🛠️ 技术学习路线</text>
      <view class="tech-roadmap">
        <view class="tech-item completed">
          <text class="tech-icon">✅</text>
          <text class="tech-name">SQL</text>
        </view>
        <text class="tech-arrow">→</text>
        <view class="tech-item completed">
          <text class="tech-icon">✅</text>
          <text class="tech-name">GitHub</text>
        </view>
        <text class="tech-arrow">→</text>
        <view class="tech-item active">
          <text class="tech-icon">🔥</text>
          <text class="tech-name">Python</text>
        </view>
        <text class="tech-arrow">→</text>
        <view class="tech-item">
          <text class="tech-icon">📦</text>
          <text class="tech-name">项目</text>
        </view>
      </view>
    </view>

    <!-- 创业项目 -->
    <view class="card startup-card">
      <text class="card-title">🚀 创业项目</text>
      <view class="startup-info">
        <text class="startup-name">社区电商</text>
        <view class="startup-meta">
          <text>💰 预算：约10万元</text>
          <text>📍 全职投入</text>
          <text>📅 2026年启动</text>
        </view>
        <view class="startup-progress">
          <view class="progress-bar">
            <view class="progress-fill" style="width: 20%"></view>
          </view>
          <text>规划阶段</text>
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
      researchList: [],
      colors: [
        'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
        'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
        'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)'
      ]
    }
  },
  computed: {
    activeCount() { return this.researchList.filter(r => r.status === '进行中').length; }
  },
  onLoad() { this.loadResearch(); },
  methods: {
    async loadResearch() {
      try {
        const res = await uni.request({ url: API_BASE + '/research' });
        if (res.statusCode === 200) this.researchList = res.data.data || [];
      } catch (e) {
        this.researchList = [
          { id: 1, name: 'CBAM新能源汽车出口', description: '碳关税政策对中国新能源汽车出口影响研究', status: '进行中', progress: 30, related_subjects: ['跨境电商', '国际贸易'] },
          { id: 2, name: '物联网智能猫舍', description: '基于物联网技术的智能宠物管理系统', status: '进行中', progress: 20, related_subjects: ['物联网', '嵌入式'] },
          { id: 3, name: 'SSM酒店管理', description: 'Spring+SpringMVC+MyBatis酒店管理系统开发', status: '计划中', progress: 0, related_subjects: ['Java Web', '数据库'] }
        ];
      }
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.stats-row { display: flex; justify-content: space-around; background: white; padding: 25rpx; border-radius: 16rpx; margin-bottom: 20rpx; }
.stat-item { text-align: center; }
.stat-icon { font-size: 36rpx; display: block; margin-bottom: 8rpx; }
.stat-value { display: block; font-size: 32rpx; font-weight: 700; }
.stat-label { display: block; font-size: 22rpx; color: #999; margin-top: 5rpx; }

.research-list { display: flex; flex-direction: column; gap: 20rpx; margin-bottom: 20rpx; }

.research-card {
  border-radius: 20rpx;
  padding: 30rpx;
  color: white;
}

.research-header { display: flex; justify-content: space-between; margin-bottom: 15rpx; }
.research-name { font-size: 34rpx; font-weight: 700; }
.status-badge {
  padding: 6rpx 20rpx;
  background: rgba(255,255,255,0.2);
  border-radius: 20rpx;
  font-size: 24rpx;
}
.status-badge.进行中 { background: #10b981; }
.status-badge.计划中 { background: #f59e0b; }

.research-desc { font-size: 26rpx; opacity: 0.95; line-height: 1.6; margin-bottom: 20rpx; display: block; }

.research-progress { margin-bottom: 15rpx; }
.progress-info { display: flex; justify-content: space-between; font-size: 24rpx; margin-bottom: 10rpx; }
.progress-bar { height: 10rpx; background: rgba(255,255,255,0.3); border-radius: 5rpx; overflow: hidden; }
.progress-fill { height: 100%; background: white; border-radius: 5rpx; }

.research-subjects { display: flex; flex-wrap: wrap; gap: 10rpx; }
.subject-tag { padding: 6rpx 16rpx; background: rgba(255,255,255,0.2); border-radius: 15rpx; font-size: 22rpx; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; margin-bottom: 20rpx; }
.card-title { font-size: 32rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }

.tech-roadmap { display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: 10rpx; }
.tech-item { display: flex; flex-direction: column; align-items: center; padding: 20rpx 30rpx; border-radius: 12rpx; background: #f5f5f5; }
.tech-item.completed { background: #d1fae5; }
.tech-item.active { background: #e0e7ff; border: 2rpx solid #6366f1; }
.tech-icon { font-size: 36rpx; margin-bottom: 8rpx; }
.tech-name { font-size: 24rpx; font-weight: 600; }
.tech-arrow { font-size: 32rpx; color: #ccc; }

.startup-card { background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%); color: white; }
.startup-name { font-size: 36rpx; font-weight: 700; display: block; margin-bottom: 15rpx; }
.startup-meta { display: flex; gap: 20rpx; font-size: 26rpx; opacity: 0.95; margin-bottom: 15rpx; }
.startup-progress { display: flex; align-items: center; gap: 15rpx; }
.startup-progress .progress-bar { flex: 1; height: 10rpx; background: rgba(255,255,255,0.3); border-radius: 5rpx; }
.startup-progress text { font-size: 24rpx; }
</style>
