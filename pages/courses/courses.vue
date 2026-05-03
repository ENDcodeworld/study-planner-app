<template>
  <view class="container">
    <!-- 用户信息卡片 -->
    <view class="profile-card">
      <view class="profile-grid">
        <view class="profile-item">
          <text class="label">学号</text>
          <text class="value">202530020345</text>
        </view>
        <view class="profile-item">
          <text class="label">宿舍</text>
          <text class="value">6A331</text>
        </view>
        <view class="profile-item">
          <text class="label">位置</text>
          <text class="value">深圳/东莞</text>
        </view>
        <view class="profile-item">
          <text class="label">学期</text>
          <text class="value">2024-2025-2</text>
        </view>
      </view>
    </view>

    <!-- 周视图 -->
    <view class="card">
      <text class="card-title">📅 本周课程</text>
      <view class="week-view">
        <view class="week-day" :class="{ today: weekday === 1 }" v-for="(day, idx) in weekDays" :key="idx">
          <text class="day-name">{{ day }}</text>
          <view class="day-courses">
            <view class="course-mini" v-for="c in getCoursesByDay(idx + 1)" :key="c.id">
              <text>{{ c.name }}</text>
            </view>
            <text v-if="getCoursesByDay(idx + 1).length === 0" class="no-course">无课</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 全部课程 -->
    <view class="card">
      <text class="card-title">📚 全部课程</text>
      <view class="courses-list">
        <view class="course-item" v-for="c in courses" :key="c.id" @click="showCourseDetail(c)">
          <view class="course-header">
            <text class="course-name">{{ c.name }}</text>
            <text class="exam-type">{{ c.exam_type || '考试' }}</text>
          </view>
          <view class="course-meta">
            <text>👤 {{ c.teacher || '-' }}</text>
            <text>📍 {{ c.classroom || '-' }}</text>
            <text>📅 {{ c.weekday_name }} {{ c.time_slot || '' }}</text>
            <text>📚 {{ c.credits || 2 }}学分</text>
          </view>
        </view>
        <view class="empty-state" v-if="courses.length === 0">
          暂无课程，点击下方添加
        </view>
      </view>
      <button class="add-btn" @click="showAddModal = true">+ 添加课程</button>
    </view>

    <!-- 添加课程弹窗 -->
    <view class="modal" v-if="showAddModal" @click="showAddModal = false">
      <view class="modal-content" @click.stop>
        <text class="modal-title">添加课程</text>
        <form @submit="addCourse">
          <input class="input" v-model="newCourse.name" placeholder="课程名称" />
          <input class="input" v-model="newCourse.teacher" placeholder="任课教师" />
          <input class="input" v-model="newCourse.classroom" placeholder="教室" />
          <view class="form-row">
            <picker :range="weekDays" @change="e => newCourse.weekday = e.detail.value + 1">
              <view class="picker">星期: {{ weekDays[newCourse.weekday - 1] || '选择' }}</view>
            </picker>
          </view>
          <input class="input" v-model="newCourse.time_slot" placeholder="时间段，如：08:00-10:00" />
          <view class="form-row">
            <input class="input half" type="number" v-model="newCourse.credits" placeholder="学分" />
            <picker :range="['考试', '考查', '论文']" @change="e => newCourse.exam_type = ['考试', '考查', '论文'][e.detail.value]">
              <view class="picker half">考核: {{ newCourse.exam_type || '考试' }}</view>
            </picker>
          </view>
          <view class="modal-btns">
            <button class="btn cancel" @click="showAddModal = false">取消</button>
            <button class="btn confirm" type="submit">保存</button>
          </view>
        </form>
      </view>
    </view>
  </view>
</template>

<script>
const API_BASE = 'http://localhost:5001/api';

export default {
  data() {
    return {
      weekDays: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'],
      courses: [],
      showAddModal: false,
      weekday: new Date().getDay() || 7,
      newCourse: {
        name: '',
        teacher: '',
        classroom: '',
        weekday: 1,
        time_slot: '',
        credits: 2,
        exam_type: '考试'
      }
    }
  },
  onLoad() {
    this.loadCourses();
  },
  methods: {
    getCoursesByDay(day) {
      return this.courses.filter(c => c.weekday === day);
    },
    async loadCourses() {
      try {
        const res = await uni.request({ url: API_BASE + '/courses' });
        if (res.statusCode === 200) {
          this.courses = res.data.data || [];
        }
      } catch (e) {
        // 默认课程
        this.courses = [
          { id: 1, name: '计算机视觉', teacher: '甘晓楠/胡琦伟', classroom: '7号楼B312', weekday: 3, time_slot: '08:00', weekday_name: '周三', credits: 3, exam_type: '考试' },
          { id: 2, name: '软件工程与UML', teacher: '金德', classroom: 'A115/A203', weekday: 4, time_slot: '白天', weekday_name: '周四', credits: 3, exam_type: '考试' },
          { id: 3, name: '市场调查', teacher: '-', classroom: '-', weekday: 2, time_slot: '-', weekday_name: '周二', credits: 2, exam_type: '考查' },
          { id: 4, name: '土木工程测量', teacher: '-', classroom: '-', weekday: 5, time_slot: '-', weekday_name: '周五', credits: 2, exam_type: '考查' },
          { id: 5, name: '电子商务', teacher: '-', classroom: '-', weekday: 1, time_slot: '-', weekday_name: '周一', credits: 2, exam_type: '考试' },
          { id: 6, name: '摄影基础理论', teacher: '-', classroom: '-', weekday: 3, time_slot: '下午', weekday_name: '周三', credits: 2, exam_type: '考查' }
        ];
      }
    },
    showCourseDetail(course) {
      uni.showModal({
        title: course.name,
        content: `教师: ${course.teacher}\n教室: ${course.classroom}\n时间: ${course.weekday_name} ${course.time_slot}\n学分: ${course.credits}\n考核: ${course.exam_type}`,
        showCancel: false
      });
    },
    async addCourse() {
      if (!this.newCourse.name) {
        uni.showToast({ title: '请输入课程名', icon: 'none' });
        return;
      }
      try {
        await uni.request({
          url: API_BASE + '/courses',
          method: 'POST',
          data: { ...this.newCourse, semester: '2024-2025-2' }
        });
        this.showAddModal = false;
        this.loadCourses();
        uni.showToast({ title: '添加成功' });
      } catch (e) {
        uni.showToast({ title: '添加失败', icon: 'none' });
      }
    }
  }
}
</script>

<style>
page { background: #f5f5f5; }

.container { padding: 20rpx; }

.profile-card {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  border-radius: 20rpx;
  padding: 25rpx;
  color: white;
  margin-bottom: 20rpx;
}

.profile-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 15rpx; }

.profile-item { text-align: center; }
.profile-item .label { display: block; font-size: 22rpx; opacity: 0.9; }
.profile-item .value { display: block; font-size: 28rpx; font-weight: 600; }

.card {
  background: white;
  border-radius: 20rpx;
  padding: 25rpx;
  margin-bottom: 20rpx;
}

.card-title { font-size: 32rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }

.week-view {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10rpx;
}

.week-day {
  background: #f5f5f5;
  border-radius: 12rpx;
  padding: 15rpx;
  min-height: 200rpx;
}

.week-day.today { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; }

.day-name { display: block; text-align: center; font-weight: 600; margin-bottom: 10rpx; font-size: 26rpx; }

.course-mini {
  background: rgba(255,255,255,0.9);
  padding: 8rpx;
  border-radius: 6rpx;
  font-size: 20rpx;
  text-align: center;
  margin-bottom: 5rpx;
}

.week-day.today .course-mini { background: rgba(255,255,255,0.3); color: white; }

.no-course { font-size: 22rpx; color: #999; text-align: center; display: block; }
.week-day.today .no-course { color: rgba(255,255,255,0.7); }

.courses-list { margin-bottom: 20rpx; }

.course-item {
  padding: 20rpx;
  background: #f9f9f9;
  border-radius: 12rpx;
  margin-bottom: 15rpx;
}

.course-header { display: flex; justify-content: space-between; margin-bottom: 10rpx; }
.course-name { font-size: 30rpx; font-weight: 600; }
.exam-type { background: #6366f1; color: white; padding: 4rpx 16rpx; border-radius: 15rpx; font-size: 22rpx; }

.course-meta { display: flex; flex-wrap: wrap; gap: 15rpx; font-size: 24rpx; color: #666; }

.add-btn {
  width: 100%;
  padding: 25rpx;
  background: #6366f1;
  color: white;
  border-radius: 12rpx;
  font-size: 30rpx;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
}

.modal-content {
  width: 90%;
  background: white;
  border-radius: 20rpx;
  padding: 30rpx;
}

.modal-title { font-size: 34rpx; font-weight: 600; display: block; margin-bottom: 25rpx; }

.input {
  width: 100%;
  padding: 20rpx;
  border: 2rpx solid #eee;
  border-radius: 10rpx;
  margin-bottom: 15rpx;
  font-size: 28rpx;
}

.form-row { display: flex; gap: 15rpx; margin-bottom: 15rpx; }
.half { flex: 1; }

.picker {
  padding: 20rpx;
  border: 2rpx solid #eee;
  border-radius: 10rpx;
  font-size: 28rpx;
}

.modal-btns { display: flex; gap: 15rpx; margin-top: 25rpx; }

.btn {
  flex: 1;
  padding: 20rpx;
  border-radius: 10rpx;
  font-size: 30rpx;
  text-align: center;
}

.cancel { background: #f5f5f5; color: #666; }
.confirm { background: #6366f1; color: white; }

.empty-state { text-align: center; padding: 40rpx; color: #999; }
</style>
