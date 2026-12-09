<template>
  <div class="analysis-container">
    <h2 class="page-title">試煉殿堂考試分析</h2>

    <!-- 1. 新開卷列表 -->
    <div class="analysis-section">
      <div class="section-header">
        <div class="header-title">新開卷試卷列表</div>
      </div>

      <el-table @row-click="goToDetail" :data="filteredNewExamListData" style="width: 100%" height="260"
        class="custom-table list-table">
        <el-table-column prop="name" label="試卷名稱" min-width="150">
          <template slot-scope="scope">
            {{ scope.row.name }}
            <el-tag size="mini" type="success" style="margin-left: 6px;">新開卷</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="檢測時程" min-width="180">
          <template slot-scope="scope">
            <div class="time-column">
              <i class="far fa-calendar-alt"></i> {{ scope.row.date }}
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="duration" label="時長" align="center"></el-table-column>
        <el-table-column prop="participants" label="參與人數" align="center">
          <template slot-scope="scope">
            {{ scope.row.participants || '-' }}
          </template>
        </el-table-column>
        <el-table-column prop="avgScore" label="平均分數" align="center">
          <template slot-scope="scope">
            <span :class="{ 'teal-text': scope.row.avgScore }">
              {{ scope.row.avgScore ? scope.row.avgScore + '分' : '-' }}
            </span>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 2. 舊考卷列表（保留原有紀錄） -->
    <div class="analysis-section" style="margin-top: 24px;">
      <div class="section-header">
        <div class="header-title">舊考卷試卷列表</div>
      </div>

      <el-table @row-click="goToDetail" :data="filteredOldExamListData" style="width: 100%" height="260"
        class="custom-table list-table">
        <el-table-column prop="name" label="試卷名稱" min-width="150">
          <template slot-scope="scope">
            {{ scope.row.name }}
            <el-tag size="mini" type="info" style="margin-left: 6px;">舊紀錄</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="檢測時程" min-width="180">
          <template slot-scope="scope">
            <div class="time-column">
              <i class="far fa-calendar-alt"></i> {{ scope.row.date }}
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="duration" label="時長" align="center"></el-table-column>
        <el-table-column prop="participants" label="參與人數" align="center">
          <template slot-scope="scope">
            {{ scope.row.participants || '-' }}
          </template>
        </el-table-column>
        <el-table-column prop="avgScore" label="平均分數" align="center">
          <template slot-scope="scope">
            <span :class="{ 'teal-text': scope.row.avgScore }">
              {{ scope.row.avgScore ? scope.row.avgScore + '分' : '-' }}
            </span>
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script>
import api from '@/config/api';

const EXAM_MASTER_SETTINGS = {
  // 新開放 1202 考卷（數字 ID: 7, 8, 9, 10）
  '7': { // ps1-1202
    'EngToChi': { time: 15 },
    'ChiToEng': { time: 15 },
    'Listening': { time: 5 }
  },
  '8': { // ms7-1202
    'EngToChi': { time: 10 },
    'ChiToEng': { time: 10 },
    'Listening': { time: 20 }
  },
  '9': { // ms8-1202
    'EngToChi': { time: 10 },
    'ChiToEng': { time: 10 },
    'Listening': { time: 5 },
    'ContextFill': { time: 15 }
  },
  '10': { // ms9-1202
    'EngToChi': { time: 10 },
    'ChiToEng': { time: 10 },
    'Listening': { time: 5 },
    'ContextFill': { time: 15 }
  },
  // 舊考卷（保留原本數字 ID: 1, 2, 3）
  '1': {
    'EngToChi': { time: 15 },
    'ChiToEng': { time: 15 },
    'Listening': { time: 5 }
  },
  '2': {
    'EngToChi': { time: 10 },
    'ChiToEng': { time: 10 },
    'Listening': { time: 5 },
    'ContextFill': { time: 15 }
  },
  '3': {
    'EngToChi': { time: 10 },
    'ChiToEng': { time: 10 },
    'Listening': { time: 5 },
    'ContextFill': { time: 15 }
  }
};

export default {
  name: 'ExamAnalysis',
  data() {
    return {
      userRole: localStorage.getItem('userRole') || 'school_admin',
      schoolType: localStorage.getItem('schoolType') || 'primary',

      currentSchoolName: '',
      // 新開卷列表（ID 7, 8, 9, 10，固定日期 12.01~01.20）
      newExamList: [
        { id: 7, code: 'ps1-1202', name: '國小英語單字檢測-2', date: '12.01~01.20', type: 'primary', participants: 0, avgScore: null },
        { id: 8, code: 'ms7-1202', name: '7年級英語單字檢測-2', date: '12.01~01.20', type: 'junior', participants: 0, avgScore: null },
        { id: 9, code: 'ms8-1202', name: '8年級英語單字檢測-2', date: '12.01~01.20', type: 'junior', participants: 0, avgScore: null },
        { id: 10, code: 'ms9-1202', name: '9年級英語單字檢測-2', date: '12.01~01.20', type: 'junior', participants: 0, avgScore: null }
      ],
      // 舊考卷列表（ID 1, 2, 3，固定日期 06.01~06.30）
      oldExamList: [
        { id: 1, code: 'ps-2', name: '國小英語單字檢測-2', date: '06.01~06.30', type: 'primary', participants: 0, avgScore: null },
        { id: 2, code: 'ms7-2', name: '7年級英語單字檢測-2', date: '06.01~06.30', type: 'junior', participants: 0, avgScore: null },
        { id: 3, code: 'ms8-2', name: '8年級英語單字檢測-2', date: '06.01~06.30', type: 'junior', participants: 0, avgScore: null }
      ],
      selectedExamId: 7,
      examOverviewData: [],
      allExamsStatsCache: {},
      allianceOptions: [],

      // 總召下拉選單用的獨立狀態
      participantSchoolOptions: [],
      selectedParticipantSchools: [],
    };
  },
  computed: {
    // 新開卷列表
    filteredNewExamListData() {
      return this.filterByRoleAndSchool(this.newExamList);
    },

    // 舊考卷列表
    filteredOldExamListData() {
      return this.filterByRoleAndSchool(this.oldExamList);
    },

    filteredOverviewData() {
      if (this.userRole === 'school_admin') {
        return [
          { grade: '6年', classroom: '1班', studentCount: 30, completedCount: 28 },
          { grade: '6年', classroom: '2班', studentCount: 25, completedCount: 25 },
          { grade: '6年', classroom: '3班', studentCount: 28, completedCount: 20 }
        ];
      } else if (this.userRole === 'union_leader') {
        return [
          { schoolName: '海之鄉國小', studentCount: 892, completedCount: 85 },
          { schoolName: '美濃國小', studentCount: 756, completedCount: 87 },
          { schoolName: '山海國小', studentCount: 721, completedCount: 83 }
        ];
      } else {
        return [
          { alliance: '海之鄉聯盟', schoolName: '海之鄉國小', studentCount: 892, completedCount: 85 },
          { alliance: '美濃書香聯盟', schoolName: '美濃國小', studentCount: 756, completedCount: 87 },
          { alliance: '山海聯盟', schoolName: '山海國小', studentCount: 721, completedCount: 83 }
        ];
      }
    }
  },
  methods: {
    filterByRoleAndSchool(list) {
      if (!Array.isArray(list)) return [];
      let filtered = list;

      if (this.userRole === 'global_leader' || this.userRole === 'union_leader') {
        return this.formatExamList(filtered);
      }

      const schoolName = this.currentSchoolName || '';
      if (schoolName.includes('國小')) {
        filtered = list.filter(item => item.type === 'primary');
      } else if (schoolName.includes('國中')) {
        filtered = list.filter(item => item.type === 'junior');
      } else {
        filtered = this.schoolType === 'primary'
          ? list.filter(item => item.type === 'primary')
          : list.filter(item => item.type === 'junior');
      }

      return this.formatExamList(filtered);
    },

    formatExamList(list) {
      if (!Array.isArray(list)) return [];
      return list.map(exam => {
        const settings = EXAM_MASTER_SETTINGS[String(exam.id)];
        const totalMinutes = settings
          ? Object.values(settings).reduce((sum, item) => sum + (Number(item.time) || 0), 0)
          : 0;
        return { ...exam, duration: `${totalMinutes}分鐘` };
      });
    },

    exportFullTable(containerId) {
      const allExams = [...this.newExamList, ...this.oldExamList];
      const currentExam = allExams.find(e => e.id === this.selectedExamId);
      const reportTitle = currentExam ? `${currentExam.name} - 考試概況報表` : '試煉殿堂考試概況報表';
      const data = this.examOverviewData || [];
      const role = this.userRole;

      const printWindow = window.open('', '_blank');
      if (!printWindow) {
        this.$message ? this.$message.error('請允許瀏覽器彈出視窗以完成匯出列印') : alert('請允許瀏覽器彈出視窗以完成匯出列印');
        return;
      }

      let tableHtml = '';

      data.forEach(item => {
        const avgScore = item.avgScore !== undefined && item.avgScore !== null ? item.avgScore : 0;

        if (role === 'global_leader') {
          tableHtml += `
        <tr class="league-row">
          <td colspan="3">${item.alliance || '未命名聯盟'} (聯盟彙總)</td>
        </tr>
        <tr class="summary-header">
          <td style="text-align: left; padding-left: 15px;">聯盟統計 (學校數：${item.schoolCount || 0} 間)</td>
          <td>${item.completedCount || 0}</td>
          <td style="color: #2A9D8F; font-weight: bold;">${avgScore} 分</td>
        </tr>
      `;

          if (item.schools && item.schools.length > 0) {
            item.schools.forEach(school => {
              const sAvg = school.avg_score !== undefined && school.avg_score !== null ? school.avg_score : 0;
              tableHtml += `
            <tr class="detail-row">
              <td style="text-align: left; padding-left: 30px;">└ ${school.school_name || ''}</td>
              <td>${school.participants || 0}</td>
              <td style="font-weight: bold;">${sAvg} 分</td>
            </tr>
          `;
            });
          }
        } else if (role === 'union_leader') {
          tableHtml += `
        <tr class="detail-row">
          <td style="text-align: left;">${item.schoolName || '-'}</td>
          <td>${item.completedCount || 0}</td>
          <td style="font-weight: bold; color: #2A9D8F;">${avgScore} 分</td>
        </tr>
      `;
        } else {
          const gradeStr = item.grade ? (String(item.grade).includes('年') ? item.grade : `${item.grade}年`) : '';
          const classStr = item.classroom ? (String(item.classroom).includes('班') ? item.classroom : `${item.classroom}班`) : '';
          const label = `${gradeStr}${classStr}` || '-';

          tableHtml += `
        <tr class="detail-row">
          <td style="text-align: left;">${label}</td>
          <td>${item.completedCount || 0}</td>
          <td style="font-weight: bold; color: #2A9D8F;">${avgScore} 分</td>
        </tr>
      `;
        }
      });

      const firstColLabel = role === 'global_leader' ? '名稱' : (role === 'union_leader' ? '學校名稱' : '班級名稱');

      printWindow.document.open();
      printWindow.document.write(`
    <!DOCTYPE html>
    <html>
    <head>
      <meta charset="utf-8">
      <title>${reportTitle}</title>
      <style>
        * { -webkit-print-color-adjust: exact !important; print-color-adjust: exact !important; box-sizing: border-box; }
        body { font-family: "PingFang TC", "Microsoft JhengHei", sans-serif; padding: 24px; color: #333; line-height: 1.5; margin: 0; }
        .header { text-align: center; margin-bottom: 20px; border-bottom: 2px solid #2A9D8F; padding-bottom: 12px; }
        .header h2 { color: #2A9D8F; margin: 0; font-size: 24px; }
        .info-bar { display: flex; justify-content: space-between; font-size: 13px; color: #666; margin: 12px 0; }
        
        table { width: 100%; border-collapse: collapse; table-layout: fixed; margin-top: 8px; }
        th, td { border: 1px solid #ddd; padding: 10px; text-align: center; font-size: 13px; }
        th { background-color: #f8f9fa; font-weight: bold; color: #264653; }

        .league-row td { 
          background-color: #2A9D8F !important; 
          color: #FFFFFF !important; 
          font-weight: bold; 
          text-align: left; 
          padding-left: 15px;
          font-size: 14px;
        }
        .summary-header td { 
          background-color: #E9F5F4 !important; 
          font-weight: bold; 
          color: #264653 !important; 
        }
        .detail-row td { border-bottom: 1px solid #eee; }

        .print-btn {
          background: #2A9D8F; color: white; border: none; padding: 10px 20px; 
          border-radius: 6px; cursor: pointer; margin-bottom: 20px; font-weight: bold; font-size: 14px;
        }
        .print-btn:hover { background: #238276; }

        @media print { 
          .no-print { display: none !important; }
          body { padding: 0; }
        }
      </style>
    </head>
    <body>
      <div class="no-print">
        <button id="printBtn" class="print-btn">確認列印 / 存為 PDF</button>
      </div>
      <div class="header">
        <h2>${reportTitle}</h2>
      </div>
      <div class="info-bar">
        <span>身分：${role === 'global_leader' ? '總召集人' : (role === 'union_leader' ? '聯盟召集人' : '學校管理員')}</span>
        <span>產生時間：${new Date().toLocaleString()}</span>
      </div>
      <table>
        <thead>
          <tr>
            <th style="width: 40%;">${firstColLabel}</th>
            <th>完成人數</th>
            <th>平均分數</th>
          </tr>
        </thead>
        <tbody>
          ${tableHtml}
        </tbody>
      </table>
    </body>
    </html>
  `);
      printWindow.document.close();

      const printBtn = printWindow.document.getElementById('printBtn');
      if (printBtn) {
        printBtn.addEventListener('click', () => {
          printWindow.print();
        });
      }
    },

    async fetchData() {
      try {
        const res = await api.get('/students/list/');
        const rawData = res.data || {};
        const results = rawData.results || [];

        this.currentSchoolName = (rawData.school_name || '').replace(/^.*?區/, '');

        if (rawData.level === 'league') {
          this.allianceOptions = results.map(l => l.league_name);

          this.examOverviewData = results.map(league => {
            const schools = league.schools || [];
            const sTotal = schools.reduce((sum, s) => sum + (Number(s.student_total) || 0), 0);
            const cTotal = schools.reduce((sum, s) => sum + (Number(s.today_competition_participants) || 0), 0);

            return {
              alliance: league.league_name,
              schoolCount: league.school_total || schools.length,
              studentCount: sTotal,
              completedCount: cTotal,
              schools: schools.map(s => ({
                ...s,
                school_name: (s.school_name || '').replace(/^.*?區/, '')
              }))
            };
          });
        } else {
          this.examOverviewData = results.map(item => ({
            grade: item.grade ? `${item.grade}年` : null,
            classroom: item.classroom ? `${item.classroom}班` : null,
            schoolName: (item.school_name || '').replace(/^.*?區/, ''),
            studentCount: item.student_total || 0,
            completedCount: item.today_competition_participants || 0
          }));
        }
      } catch (err) {
        console.error('獲取概況失敗', err);
      }
    },

    mapStatsToExamItem(exam, statsData) {
      if (!statsData) return { ...exam };

      const d = Array.isArray(statsData) ? statsData[0] : statsData;
      let avg = 0;
      let part = 0;

      if (this.userRole === 'global_leader') {
        avg = d?.global_avg_score ?? 0;
        part = d?.participants ?? 0;
      } else if (this.userRole === 'union_leader') {
        avg = d?.league_avg_score ?? 0;
        part = d?.participants ?? 0;
      } else {
        avg = d?.total_avg_score ?? 0;
        part = d?.participants ?? 0;
      }

      // 保留 exam.date 固定顯示（新開卷：12.01~01.20；舊考卷：06.01~06.30）
      return {
        ...exam,
        avgScore: avg,
        participants: part
      };
    },

    async fetchAllExamStats() {
      try {
        const allTargetExams = [...this.newExamList, ...this.oldExamList];
        const requests = allTargetExams.map(exam =>
          api.post('/students/exam-stats/', { exam_id: exam.id })
            .then(res => ({ id: exam.id, data: res.data }))
            .catch(() => ({ id: exam.id, data: null }))
        );

        const results = await Promise.all(requests);
        const resultMap = new Map();

        results.forEach(r => {
          resultMap.set(r.id, r.data);
          if (r.data) {
            this.allExamsStatsCache[r.id] = r.data;
          }
        });

        this.newExamList = this.newExamList.map(exam =>
          this.mapStatsToExamItem(exam, resultMap.get(exam.id))
        );
        this.oldExamList = this.oldExamList.map(exam =>
          this.mapStatsToExamItem(exam, resultMap.get(exam.id))
        );

        if (this.newExamList.length > 0) {
          this.updateBottomTable(this.newExamList[0].id);
        }
      } catch (err) {
        console.error('統計數據加載失敗', err);
      }
    },

    updateBottomTable(examId) {
      const data = this.allExamsStatsCache[examId];
      if (!data) return;

      this.selectedExamId = examId;

      if (this.userRole === 'global_leader') {
        this.examOverviewData = (data.leagues || []).map(l => ({
          alliance: l.league_name,
          schoolCount: (l.schools || []).length,
          completedCount: l.participants || 0,
          avgScore: l.league_avg_score ?? 0,
          schools: (l.schools || []).map(s => ({
            ...s,
            school_name: (s.school_name || '').replace(/^.*?區/, ''),
            avg_score: s.avg_score ?? 0
          }))
        }));
      } else if (this.userRole === 'union_leader') {
        const league = Array.isArray(data) ? data[0] : (data.leagues ? data.leagues[0] : {});
        this.examOverviewData = (league.schools || []).map(s => ({
          schoolName: (s.school_name || '').replace(/^.*?區/, ''),
          completedCount: s.participants || 0,
          avgScore: s.avg_score ?? 0
        }));
      } else {
        this.examOverviewData = (data.classes || []).map(c => ({
          grade: c.grade + '年',
          classroom: c.classroom + '班',
          completedCount: c.participants || 0,
          avgScore: c.avg_score ?? 0
        }));
      }
    },

    handleExamClick(row) {
      this.updateBottomTable(row.id);
    },

    goToDetail(row) {
      console.log('查看試卷詳情, ID:', row.id, '名稱:', row.name);
      this.$router.push({
        path: '/exam-detail',
        query: {
          id: row.id,
          name: row.name
        }
      });
    }
  },
  async mounted() {
    await this.fetchData();
    await this.fetchAllExamStats();
  }
};
</script>


<style lang="scss" scoped>
.analysis-container {
  padding: 24px;
  background-color: #F5F7FA;
  min-height: 100vh;
  margin-left: 90px;
  text-align: left;

  .page-title {
    font-size: 32px;
    font-weight: bold;
    color: $main-back-blue-text;
    margin-bottom: 30px;
  }
}

.analysis-section {
  background: #FFFFFF;
  border-radius: 16px;
  padding: 24px;
  margin-bottom: 24px;
  @include main-box-shadow;

  .section-header {
    @include flex-center;
    justify-content: space-between;
    margin-bottom: 20px;

    .header-title {
      font-size: 18px;
      font-weight: bold;
      color: $main-black-text;
      @include flex-center;
      gap: 10px;

      i {
        color: $main-green;
      }
    }

    .header-actions {
      display: flex;
      gap: 10px;
    }
  }
}

.custom-table {
  width: 100%;

  ::v-deep {
    .el-table__row {
      cursor: pointer;
    }

    th {
      background-color: transparent !important;
      color: $main-black-text;
      font-weight: bold;
      border-bottom: 1.5px solid #F0F2F5;
    }

    .teal-text {
      color: $main-green;
      font-weight: bold;
    }
  }

  .time-column {
    color: $main-grey-text;

    i {
      width: 16px;
      color: #999;
    }
  }
}

.action-btn {
  @include back-system-action-btn
}

.teal-select.small {
  width: 130px;

  ::v-deep .el-input__inner {
    background-color: #F5F7FA;
    border: none;
    border-radius: 8px;
    height: 36px;
    line-height: 36px;
  }
}

.chart-wrapper {
  width: 100%;
  margin-top: 10px;
}

@media (orientation: landscape) and (max-height: 767.98px) and (pointer: coarse) {
  .analysis-container {
    margin-left: 0;
  }
}
</style>