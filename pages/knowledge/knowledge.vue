<template>
  <view class="container">
    <!-- AI总结区 -->
    <view class="ai-card">
      <text class="ai-title">🤖 AI智能总结</text>
      <textarea class="ai-input" v-model="aiInput" placeholder="输入学习内容，让AI帮你生成结构化笔记..." />
      <view class="form-row">
        <input class="input half" v-model="aiSubject" placeholder="科目" />
        <input class="input half" v-model="aiChapter" placeholder="章节" />
      </view>
      <button class="ai-btn" @click="callAI" :disabled="aiLoading">
        {{ aiLoading ? 'AI思考中...' : '让AI总结' }}
      </button>
      <view class="ai-result" v-if="aiResult">
        <text class="result-title">📝 AI总结结果</text>
        <text class="result-content">{{ aiResult }}</text>
        <button class="save-btn" @click="saveToKnowledge">保存到知识点库</button>
      </view>
    </view>

    <!-- 知识点列表 -->
    <view class="card">
      <view class="card-header">
        <text class="card-title">📚 知识笔记</text>
        <text class="add-btn" @click="showAdd = true">+ 添加</text>
      </view>
      
      <view class="knowledge-list">
        <view class="knowledge-item" :class="{ 'needs-review': p.needs_review }" v-for="p in points" :key="p.id" @click="showDetail(p)">
          <view class="knowledge-header">
            <text class="knowledge-title">{{ p.title }}</text>
            <text class="needs-review-tag" v-if="p.needs_review">待复习</text>
          </view>
          <view class="knowledge-meta">
            <text>📖 {{ p.subject }}</text>
            <text>📑 {{ p.chapter }}</text>
            <text>🔄 {{ p.review_count }}次</text>
          </view>
          <view class="mastery-bar">
            <view class="mastery-fill" :style="{ width: p.mastery + '%' }"></view>
          </view>
          <text class="mastery-text">掌握度 {{ p.mastery }}%</text>
        </view>
        
        <view class="empty-state" v-if="points.length === 0">
          暂无知识点
        </view>
      </view>
    </view>

    <!-- 添加弹窗 -->
    <view class="modal" v-if="showAdd" @click="showAdd = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">添加知识点</text>
        <input class="input" v-model="newPoint.title" placeholder="知识点标题" />
        <view class="form-row">
          <input class="input half" v-model="newPoint.subject" placeholder="科目" />
          <input class="input half" v-model="newPoint.chapter" placeholder="章节" />
        </view>
        <textarea class="textarea" v-model="newPoint.content" placeholder="知识点内容..." />
        <view class="modal-btns">
          <button class="btn cancel" @click="showAdd = false">取消</button>
          <button class="btn confirm" @click="addPoint">保存</button>
        </view>
      </view>
    </view>

    <!-- 详情弹窗 -->
    <view class="modal" v-if="showDetailModal" @click="showDetailModal = false">
      <view class="modal-content large" @click.stop>
        <text class="modal-title">{{ currentPoint.title }}</text>
        <view class="detail-meta">
          <text>📖 {{ currentPoint.subject }}</text>
          <text>📑 {{ currentPoint.chapter }}</text>
        </view>
        <text class="detail-content">{{ currentPoint.content }}</text>
        <view class="modal-btns">
          <button class="btn cancel" @click="showDetailModal = false">关闭</button>
          <button class="btn confirm" @click="markReviewed">完全掌握 ✓</button>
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
      points: [],
      aiInput: '',
      aiSubject: '',
      aiChapter: '',
      aiResult: '',
      aiLoading: false,
      showAdd: false,
      showDetailModal: false,
      currentPoint: {},
      newPoint: { title: '', subject: '', chapter: '', content: '' }
    }
  },
  onLoad() { this.loadKnowledge(); },
  methods: {
    async loadKnowledge() {
      try {
        const res = await uni.request({ url: API_BASE + '/knowledge' });
        if (res.statusCode === 200) this.points = res.data.data || [];
      } catch (e) { this.points = []; }
    },
    async callAI() {
      if (!this.aiInput) return;
      this.aiLoading = true;
      this.aiResult = '';
      
      try {
        const res = await uni.request({
          url: API_BASE + '/ai/summarize',
          method: 'POST',
          data: { text: this.aiInput, subject: this.aiSubject, chapter: this.aiChapter }
        });
        if (res.statusCode === 200) {
          this.aiResult = res.data.data?.summary || 'AI服务未启用，请安装Ollama';
        }
      } catch (e) {
        this.aiResult = '[离线模式] ' + this.aiInput.substring(0, 100) + '...';
      }
      
      this.aiLoading = false;
    },
    saveToKnowledge() {
      this.newPoint.title = this.aiChapter || 'AI总结';
      this.newPoint.subject = this.aiSubject;
      this.newPoint.content = this.aiResult;
      this.aiResult = '';
      this.showAdd = true;
    },
    async addPoint() {
      if (!this.newPoint.title) return;
      try {
        await uni.request({ url: API_BASE + '/knowledge', method: 'POST', data: this.newPoint });
        this.showAdd = false;
        this.newPoint = { title: '', subject: '', chapter: '', content: '' };
        this.loadKnowledge();
      } catch (e) {}
    },
    showDetail(point) {
      this.currentPoint = point;
      this.showDetailModal = true;
    },
    async markReviewed() {
      try {
        await uni.request({ url: API_BASE + '/knowledge', method: 'PUT', data: { id: this.currentPoint.id, mastery: 100 } });
        this.showDetailModal = false;
        this.loadKnowledge();
      } catch (e) {}
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }
.container { padding: 20rpx; }

.ai-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20rpx;
  padding: 25rpx;
  margin-bottom: 20rpx;
  color: white;
}
.ai-title { font-size: 32rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }
.ai-input, .ai-result {
  width: 100%;
  background: rgba(255,255,255,0.95);
  border-radius: 12rpx;
  padding: 20rpx;
  margin-bottom: 15rpx;
  font-size: 28rpx;
  color: #333;
}
.ai-input { min-height: 150rpx; }
.ai-result { padding: 25rpx; }
.result-title { font-weight: 600; display: block; margin-bottom: 15rpx; color: #333; }
.result-content { white-space: pre-wrap; line-height: 1.6; color: #555; display: block; margin-bottom: 20rpx; }
.save-btn {
  width: 100%;
  padding: 20rpx;
  background: #10b981;
  color: white;
  border-radius: 10rpx;
  font-size: 28rpx;
}
.input { width: 100%; padding: 20rpx; border: 2rpx solid rgba(255,255,255,0.3); border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; background: rgba(255,255,255,0.9); color: #333; }
.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.half { flex: 1; }
.ai-btn { width: 100%; padding: 25rpx; background: white; color: #667eea; border-radius: 12rpx; font-size: 30rpx; font-weight: 600; }

.card { background: white; border-radius: 20rpx; padding: 25rpx; margin-bottom: 20rpx; }
.card-header { display: flex; justify-content: space-between; margin-bottom: 20rpx; }
.card-title { font-size: 32rpx; font-weight: 600; }
.add-btn { color: #6366f1; font-size: 28rpx; }

.knowledge-list { display: flex; flex-direction: column; gap: 15rpx; }
.knowledge-item {
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  border-left: 6rpx solid #6366f1;
}
.knowledge-item.needs-review { border-left-color: #ef4444; }
.knowledge-header { display: flex; justify-content: space-between; margin-bottom: 10rpx; }
.knowledge-title { font-size: 30rpx; font-weight: 600; }
.needs-review-tag { background: #fee2e2; color: #991b1b; padding: 4rpx 16rpx; border-radius: 15rpx; font-size: 22rpx; }
.knowledge-meta { display: flex; gap: 15rpx; font-size: 24rpx; color: #999; margin-bottom: 10rpx; }
.mastery-bar { height: 8rpx; background: #eee; border-radius: 4rpx; overflow: hidden; margin-bottom: 8rpx; }
.mastery-fill { height: 100%; background: linear-gradient(90deg, #10b981, #34d399); }
.mastery-text { font-size: 22rpx; color: #666; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }

.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 999; }
.modal-content { width: 90%; background: white; border-radius: 20rpx; padding: 30rpx; }
.modal-content.large { max-height: 80vh; overflow-y: auto; }
.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }
.input { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; }
.textarea { width: 100%; padding: 20rpx; border: 2rpx solid #eee; border-radius: 10rpx; margin-bottom: 15rpx; font-size: 28rpx; height: 150rpx; }
.detail-meta { display: flex; gap: 20rpx; font-size: 26rpx; color: #666; margin-bottom: 20rpx; }
.detail-content { white-space: pre-wrap; line-height: 1.8; color: #333; display: block; margin-bottom: 20rpx; }
.modal-btns { display: flex; gap: 15rpx; margin-top: 20rpx; }
.btn { flex: 1; padding: 20rpx; border-radius: 10rpx; font-size: 30rpx; text-align: center; }
.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }
</style>
