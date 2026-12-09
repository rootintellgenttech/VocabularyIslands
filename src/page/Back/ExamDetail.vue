<template>
  <div class="detail-container" v-loading="isLoading" element-loading-text="載入考試分析數據中...">
    <div class="detail-header">
      <div class="back-link" @click="$router.back()">
        <i class="el-icon-arrow-left"></i> 試卷名稱：{{ examName }}
      </div>
    </div>

    <div class="detail-section">
      <div class="section-header">
        <div class="header-title">
          <i class="fas fa-chart-bar"></i> 考試結果分佈
        </div>

        <div class="header-actions">
          <el-select v-if="userRole === 'global_leader'" v-model="selectedAlliance" placeholder="選擇聯盟"
            class="teal-select" @change="handleAllianceChange">
            <el-option v-for="item in allianceOptions" :key="item.id" :label="item.name" :value="item.id"></el-option>
          </el-select>

          <el-select v-if="userRole === 'global_leader' || userRole === 'union_leader'" v-model="selectedSchools"
            multiple collapse-tags placeholder="選擇查看學校 (可多選)" class="teal-select multi-select"
            @change="updateChartData">
            <el-option v-for="item in schoolOptions" :key="item.id" :label="item.name" :value="item.id"></el-option>
          </el-select>

          <el-select v-if="userRole === 'school_admin'" v-model="selectedClasses" multiple placeholder="選擇查看班級"
            class="teal-select" @change="updateChartData">
            <el-option v-for="item in classOptions" :key="item" :label="item" :value="item"></el-option>
          </el-select>
        </div>
      </div>

      <div class="chart-wrapper" style="min-height: 350px;">
        <apexchart v-if="hasChartData" type="bar" height="350" :options="distChartOptions" :series="filteredDistSeries">
        </apexchart>

        <div v-else-if="!isLoading" class="empty-chart-tips"
          style="height: 350px; display: flex; flex-direction: column; justify-content: center; align-items: center; background-color: #fcfcfc; border-radius: 8px; border: 1px dashed #ebeef5;">
          <i class="fas fa-chart-bar" style="font-size: 48px; color: #DCDFE6; margin-bottom: 15px;"></i>
          <p style="margin: 0; font-size: 16px; font-weight: bold; color: #909399;">所選條件目前尚無考試數據</p>
        </div>
      </div>
    </div>

    <div class="detail-section">
      <div class="section-header">
        <div class="header-title">
          <i class="fas fa-table"></i> 試卷名稱成績分析
        </div>
        <button class="action-btn" @click="exportFullTable">
          <i class="fas fa-download"></i> 匯出報表
        </button>
      </div>

      <div id="export-table-container" style="background-color: white; padding: 10px; border-radius: 8px;">
        <el-table :data="schoolResultData" height="400" style="width: 100%" class="custom-table">
          <el-table-column v-if="userRole === 'global_leader'" type="expand">
            <template slot-scope="props">
              <div class="expand-table-wrapper" style="padding: 20px; background: #f9f9f9;">
                <h4 style="color: #2A9D8F; margin-bottom: 10px;">{{ props.row.allianceName }} - 學校明細</h4>
                <el-table :data="props.row.schools" border size="mini">
                  <el-table-column prop="school_name" label="學校名稱"></el-table-column>
                  <el-table-column prop="student_total" label="學生總人數" align="center"></el-table-column>
                  <el-table-column prop="participants" label="參與人數" align="center"></el-table-column>
                  <el-table-column label="平均分數" align="center">
                    <template slot-scope="sub">{{ sub.row.avg_score }} 分</template>
                  </el-table-column>
                </el-table>
              </div>
            </template>
          </el-table-column>

          <el-table-column v-if="userRole === 'global_leader'" prop="allianceName" label="聯盟名稱"
            min-width="150"></el-table-column>
          <el-table-column v-if="userRole === 'union_leader'" prop="schoolName" label="學校名稱"
            min-width="150"></el-table-column>
          <el-table-column v-if="userRole === 'school_admin'" label="班級">
            <template slot-scope="scope">{{ scope.row.grade }}年{{ scope.row.classroom }}班</template>
          </el-table-column>

          <el-table-column prop="totalStudents" label="學生總人數" align="center" min-width="150"></el-table-column>
          <el-table-column prop="participants" label="參與人數" align="center" min-width="150"></el-table-column>
          <el-table-column label="平均分數" align="center" min-width="150">
            <template slot-scope="scope">
              <span class="status-pill green">{{ scope.row.avgScore }} 分</span>
            </template>
          </el-table-column>

          <el-table-column v-if="userRole === 'school_admin'" label="分析" align="center" min-width="120">
            <template slot-scope="scope">
              <el-button class="check-result-btn" @click="openClassDetail(scope.row)">
                查看班級成績
              </el-button>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <el-dialog :visible.sync="showDetailDialog" width="80%" custom-class="score-detail-dialog">
        <div class="dialog-inner">
          <div class="dialog-header-box">
            <span class="exam-tag">{{ examName }}</span>
            <span class="class-info">{{ dialogTitle }}</span>
          </div>

          <el-row :gutter="20" class="summary-cards">
            <el-col :span="6">
              <div class="stat-box">
                <p class="val">{{ currentDetailStats.participants }}</p>
                <p class="lab">參與人數</p>
              </div>
            </el-col>
            <el-col :span="6">
              <div class="stat-box">
                <p class="val green">{{ currentDetailStats.avgScore }}</p>
                <p class="lab">平均分數</p>
              </div>
            </el-col>
            <el-col :span="6">
              <div class="stat-box">
                <p class="val teal">{{ currentDetailStats.highest }}</p>
                <p class="lab">最高分</p>
              </div>
            </el-col>
            <el-col :span="6">
              <div class="stat-box">
                <p class="val gray">{{ currentDetailStats.lowest }}</p>
                <p class="lab">最低分</p>
              </div>
            </el-col>
          </el-row>

          <el-row :gutter="40">
            <el-col :span="14">
              <el-table :data="detailListData" size="small" height="350" class="student-detail-table">
                <el-table-column label="學生姓名" prop="name"></el-table-column>
                <el-table-column label="班級" prop="classroom" align="center"></el-table-column>
                <el-table-column label="分數" prop="score" align="center">
                  <template slot-scope="scope">
                    <span style="color: #2A9D8F; font-weight: bold;">{{ scope.row.score }}</span>
                  </template>
                </el-table-column>
              </el-table>
            </el-col>

            <el-col :span="10">
              <h4 style="margin-bottom:15px; color: #606266;">成績分佈詳情</h4>
              <table class="distribution-table">
                <tr v-for="(count, range) in scoreDistribution" :key="range">
                  <td class="range">{{ range }} 分</td>
                  <td class="count">{{ count }} 人</td>
                </tr>
              </table>
            </el-col>
          </el-row>

          <div class="dialog-footer">
            <button class="action-btn" @click="exportClassScore">打印報表</button>
            <button class="close-btn" @click="showDetailDialog = false">關閉</button>
          </div>
        </div>
      </el-dialog>
    </div>
  </div>
</template>

<script>
import api from '@/config/api';
const EXAM_TYPE_MAP = {
  // 新開放 1202 考卷
  '7': 'primary',  // ps1-1202 國小英語單字檢測-2
  '8': 'junior',   // ms7-1202 7年級英語單字檢測-2
  '9': 'junior',   // ms8-1202 8年級英語單字檢測-2
  '10': 'junior',  // ms9-1202 9年級英語單字檢測-2
  // 舊考卷對應保留
  '1': 'primary',
  '2': 'junior',
  '3': 'junior'
};

export default {
  name: 'ExamDetail',
  data() {

    return {
      isLoading: true, // 控制全頁資料載入狀態
      userRole: localStorage.getItem('userRole') || 'school_admin',
      examName: this.$route.query.name || '未定義試卷',
      examId: Number(this.$route.query.id) || 7,
      rawStatsData: null, // 儲存 API 回傳的統計對象
      rawListData: [],    // 儲存 list API 的原始結果

      globalStats: { avg: 0, participants: 0, highest: 0, lowest: 0 },

      // 篩選器資料
      allianceOptions: [],
      schoolOptions: [],
      classOptions: [],
      selectedAlliance: '',
      selectedSchools: [],
      selectedClasses: [],

      // 表格與圖表數據
      schoolResultData: [],
      filteredDistSeries: [],

      // 彈窗狀態
      showDetailDialog: false,
      currentClassInfo: '',
      studentListData: [],
      scoreDistribution: {},

      distChartOptions: {
        chart: { type: 'bar', stacked: true, toolbar: { show: true } },
        plotOptions: { bar: { columnWidth: '20%', borderRadius: 2 } },
        xaxis: {
          categories: ['0-9', '10-19', '20-29', '30-39', '40-49', '50-59', '60-69', '70-79', '80-89', '90-99', '100'],
          title: { text: '成績區間' }
        },
        yaxis: { title: { text: '人數' } },
        legend: { position: 'bottom' },
        colors: ['#2A9D8F', '#E76F51', '#264653', '#F4A261', '#E9C46A']
      },
      dialogTitle: '',
      listLabel: '',
      detailListData: [],
      currentDetailStats: { participants: 0, avgScore: 0, highest: 0, lowest: 0 },
    };
  },
  computed: {
    // 判斷圖表是否有有效數據可以顯示
    hasChartData() {
      // 1. 如果 series 是空的，代表沒選學校，直接回傳 false
      if (!this.filteredDistSeries || this.filteredDistSeries.length === 0) {
        return false;
      }

      // 2. 如果有選學校，但該學校的參與人數為 0 (所有的區間數據都是 0)
      // 視為「無數據」，避免圖表畫出一排平坦的 0
      const isAllZero = this.filteredDistSeries.every(series =>
        series.data.every(val => val === 0)
      );

      return !isAllZero;
    }
  },
  methods: {
    initFilterSettings() {
      if (this.userRole === 'school_admin') {
        this.selectedClasses = [this.classOptions[0]];
      }
    },
    exportFullTable() {
      const reportTitle = `${this.examName} - 成績分析報表`;
      const data = this.schoolResultData || [];
      const role = this.userRole;
      const isGlobal = role === 'global_leader';

      const printWindow = window.open('', '_blank');
      if (!printWindow) {
        this.$message ? this.$message.error('請允許瀏覽器彈出視窗以完成匯出列印') : alert('請允許瀏覽器彈出視窗以完成匯出列印');
        return;
      }

      let tableHtml = '';

      data.forEach(item => {
        if (isGlobal) {
          // 總召模式：聯盟彙總行
          tableHtml += `
        <tr class="league-row">
          <td colspan="4">${item.allianceName || '未命名聯盟'} (聯盟彙總)</td>
        </tr>
        <tr class="summary-header">
          <td>學校總數: ${item.schoolCount || 0} 間</td>
          <td>學生總數: ${item.totalStudents || 0}</td>
          <td>參與人數: ${item.participants || 0}</td>
          <td style="color: #2A9D8F; font-weight: bold;">平均分數: ${item.avgScore || 0} 分</td>
        </tr>
      `;

          // 渲染下屬學校明細
          if (item.schools && item.schools.length > 0) {
            item.schools.forEach(school => {
              tableHtml += `
            <tr class="detail-row">
              <td style="text-align: left; padding-left: 30px;">└ ${school.school_name || ''}</td>
              <td>${school.student_total || 0}</td>
              <td>${school.participants || 0}</td>
              <td style="font-weight: bold;">${school.avg_score || 0} 分</td>
            </tr>
          `;
            });
          }
        } else {
          // 一般行政/老師模式：平鋪結構 (學校或班級)
          const label = (role === 'school_admin')
            ? `${item.grade}年${item.classroom}班`
            : (item.schoolName || '-');

          tableHtml += `
        <tr class="detail-row">
          <td style="text-align: left;">${label}</td>
          <td>${item.totalStudents || 0}</td>
          <td>${item.participants || 0}</td>
          <td style="font-weight: bold; color: #2A9D8F;">${item.avgScore || 0} 分</td>
        </tr>
      `;
        }
      });

      const firstColLabel = isGlobal ? '名稱' : (role === 'school_admin' ? '班級' : '學校名稱');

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
        .header-box { text-align: center; margin-bottom: 20px; border-bottom: 2px solid #2A9D8F; padding-bottom: 12px; }
        .header-box h2 { color: #2A9D8F; margin: 0; font-size: 24px; }
        .info-bar { display: flex; justify-content: space-between; font-size: 13px; color: #666; margin: 12px 0; }
        
        table { width: 100%; border-collapse: collapse; table-layout: fixed; margin-top: 8px; }
        th, td { border: 1px solid #ddd; padding: 10px 8px; text-align: center; font-size: 13px; }
        th { background-color: #f8f9fa; font-weight: bold; color: #264653; }

        .league-row td { 
          background-color: #2A9D8F !important; 
          color: #FFFFFF !important; 
          font-weight: bold; 
          font-size: 15px;
        }
        
        .summary-header td { 
          background-color: #E9F5F4 !important; 
          font-weight: bold; 
          color: #264653 !important;
        }

        .detail-row td { border-bottom: 1px solid #eee; }

        .btn-print { 
          background: #2A9D8F; color: white; border: none; padding: 10px 20px; 
          border-radius: 6px; cursor: pointer; margin-bottom: 20px; font-weight: bold; font-size: 14px;
        }
        .btn-print:hover { background: #238276; }

        @media print { 
          .no-print { display: none !important; }
          body { padding: 0; }
        }
      </style>
    </head>
    <body>
      <div class="no-print">
        <button id="printBtn" class="btn-print">確認列印 / 存為 PDF</button>
      </div>
      <div class="header-box">
        <h2>${reportTitle}</h2>
      </div>
      <div class="info-bar">
        <span>報表類型：成績分析</span>
        <span>產生時間：${new Date().toLocaleString()}</span>
      </div>
      <table>
        <thead>
          <tr>
            <th style="width: 35%;">${firstColLabel}</th>
            <th>學生總人數</th>
            <th>參與人數</th>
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
    exportClassScore() {
      // 1. 準備數據字串
      // 成績分佈行
      let distRows = "";
      Object.entries(this.scoreDistribution).forEach(([range, count]) => {
        distRows += `<tr><td style="width:60%; font-weight:bold;">${range}</td><td>${count} 人</td></tr>`;
      });

      // 學生名單行
      let studentRows = "";
      this.studentListData.forEach((s) => {
        studentRows += `
        <tr>
          <td>${s.name}</td>
          <td>${s.classroom}</td>
          <td style="color:#2A9D8F; font-weight:bold;">${s.score}</td>
        </tr>`;
      });

      // 2. 打開新視窗
      const printWindow = window.open("", "_blank");

      // 3. 寫入完整 HTML 與 打印專用 CSS
      printWindow.document.write(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>成績分析報表 - ${this.examName}</title>
        <style>
          body { font-family: "PingFang TC", "Microsoft JhengHei", sans-serif; padding: 40px; color: #333; line-height: 1.5; }
          .header { text-align: center; margin-bottom: 30px; border-bottom: 3px solid #333; padding-bottom: 10px; }
          .exam-tag { background: #E0E0E0; padding: 5px 15px; border-radius: 5px; font-size: 24px; font-weight: bold; margin-right: 15px; }
          .class-info { font-size: 24px; font-weight: bold; }
          
          /* 統計卡片區域 */
          .summary-container { display: flex; justify-content: space-between; margin-bottom: 30px; gap: 15px; }
          .stat-box { flex: 1; border: 1px solid #ccc; padding: 15px; text-align: center; border-radius: 10px; }
          .stat-val { font-size: 28px; font-weight: bold; display: block; }
          .stat-lab { font-size: 14px; color: #666; }
          
          /* 表格樣式 */
          .section-title { font-size: 18px; font-weight: bold; border-left: 8px solid #2A9D8F; padding-left: 12px; margin: 30px 0 15px; }
          table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
          th, td { border: 1px solid #333; padding: 10px; text-align: center; font-size: 14px; }
          th { background: #F5F7FA; }

          .new-page-section {
            page-break-before: always; 
            break-before: page;        
          }
          
          @media print {
            @page { size: A4; margin: 15mm; }
            button { display: none; }
          }
        </style>
      </head>
      <body>
        <div class="header">
          <span class="class-info">${this.currentClassInfo}</span>
          <h1 style="margin-top:10px;">${this.examName}</h1>
        </div>

        <div class="summary-container">
          <div class="stat-box"><span class="stat-val">156</span><span class="stat-lab">參與人數</span></div>
          <div class="stat-box"><span class="stat-val" style="color:#2ecc71;">82</span><span class="stat-lab">平均分數</span></div>
          <div class="stat-box"><span class="stat-val" style="color:#2A9D8F;">95</span><span class="stat-lab">最高分</span></div>
          <div class="stat-box"><span class="stat-val" style="color:#606266;">65</span><span class="stat-lab">最低分</span></div>
        </div>

        <div class="section-title">成績分佈</div>
        <table style="width: 100%; margin-left: 0;">
          <thead><tr><th>成績區間</th><th>人數</th></tr></thead>
          <tbody>${distRows}</tbody>
        </table>
<div class="new-page-section">
        <div class="section-title">學生明細 (全體人員)</div>
        <table>
          <thead>
            <tr><th>學生姓名</th><th>班級</th><th>分數</th></tr>
          </thead>
          <tbody>${studentRows}</tbody>
        </table>
</div>
        <script>
          // 確保圖片或資源加載完成後自動觸發打印
          window.onload = function() {
            window.print();
            // 打印完後若老師關閉打印視窗，可選擇是否自動關閉此分頁
            // window.close(); 
          };
        <\/script>
      </body>
      </html>
    `);

      //  關閉文件流以觸發渲染
      printWindow.document.close();
    },
    async fetchExamDetailData() {
      this.isLoading = true;
      try {
        const [statsRes, listRes] = await Promise.all([
          api.post('/students/exam-stats/', { exam_id: this.examId }),
          api.get('/students/list/')
        ]);

        this.rawStatsData = statsRes.data;
        this.rawListData = listRes.data.results || listRes.data || [];

        const d = statsRes.data;
        const firstData = Array.isArray(d) ? d[0] : d;
        this.globalStats.avg = firstData?.global_avg_score || firstData?.league_avg_score || 0;
        this.globalStats.participants = firstData?.participants || 0;

        if (this.userRole === 'global_leader') {
          this.processGlobalData(d, this.rawListData);
        } else if (this.userRole === 'union_leader') {
          this.processUnionData(d, this.rawListData);
        } else {
          this.processTeacherData(d, this.rawListData);
        }
      } catch (err) {
        console.error("載入失敗", err);
        this.$message && this.$message.error('考試分析數據載入失敗，請稍後再試');
      } finally {
        this.isLoading = false;
      }
    },

    //  總召資料處理 
    processGlobalData(stats, list) {
      const leagueData = Array.isArray(stats) ? stats : (stats.leagues || []);
      const currentExamType = EXAM_TYPE_MAP[this.examId];

      const filterByKeyword = (name) => {
        return currentExamType === 'primary' ? name.includes('國小') : name.includes('國中');
      };

      this.allianceOptions = leagueData.map(l => ({ name: l.league_name, id: l.league_name }));

      const flatListSchools = Array.isArray(list) ? list : (list.results || []);

      this.schoolResultData = leagueData.map(l => {
        const validSchoolsAtThisLevel = (l.schools || []).filter(s => filterByKeyword(s.school_name));

        // 計算該聯盟內所有學校的總人數累加
        const computedTotalStudents = validSchoolsAtThisLevel.reduce((sum, s) => {
          const ms = flatListSchools.find(v => v.school_name === s.school_name) || {};
          return sum + (Number(ms.student_total) || 0);
        }, 0);

        return {
          allianceName: l.league_name,
          schoolCount: validSchoolsAtThisLevel.length,
          totalStudents: computedTotalStudents,
          participants: validSchoolsAtThisLevel.reduce((sum, s) => sum + (s.participants || 0), 0),
          avgScore: l.league_avg_score || 0,
          schools: validSchoolsAtThisLevel.map(s => {
            const ms = flatListSchools.find(v => v.school_name === s.school_name) || {};
            return {
              ...s,
              school_name: (s.school_name || "").replace(/^.*?區/, ''),
              student_total: Number(ms.student_total) || 0
            };
          })
        };
      }).filter(item => item.schoolCount > 0);

      if (this.allianceOptions.length > 0) {
        this.selectedAlliance = this.allianceOptions[0].id;
        this.handleAllianceChange(this.selectedAlliance);
      }
    },

    // 聯盟召集人資料處理 
    processUnionData(stats, list) {
      const currentExamType = EXAM_TYPE_MAP[this.examId];
      const leagueStats = Array.isArray(stats) ? stats[0] : (stats.leagues ? stats.leagues[0] : stats);
      if (!leagueStats) return;

      const listSchools = list.results || (Array.isArray(list) ? list : []);

      const filterByKeyword = (schoolName) => {
        if (currentExamType === 'primary') {
          return schoolName.includes('國小');
        } else if (currentExamType === 'junior') {
          return schoolName.includes('國中');
        }
        return true;
      };

      this.schoolOptions = (leagueStats.schools || [])
        .filter(s => filterByKeyword(s.school_name))
        .map(s => ({
          id: s.school_name,
          name: s.school_name.replace(/^.*?區/, '')
        }));

      // this.selectedSchools = this.schoolOptions.map(s => s.id);

      this.selectedSchools = (leagueStats.schools || [])
        .filter(s => filterByKeyword(s.school_name))
        .map(s => s.school_name);

      // 設定外層主表格顯示資料
      this.schoolResultData = (leagueStats.schools || [])
        .filter(s => filterByKeyword(s.school_name))
        .map(s => {
          // 直接在聯盟學校清單中尋找對應的學生成員總數
          const ms = listSchools.find(v => v.school_name === s.school_name) || {};

          return {
            schoolName: (s.school_name || "").replace(/^.*?區/, ''),
            totalStudents: Number(ms.student_total) || 0,
            participants: s.participants || 0,
            avgScore: s.avg_score || 0
          };
        });

      this.updateChartData();
    },

    //  老師資料處理 
    processTeacherData(stats, list) {
      // 1. 設定班級下拉選單
      this.classOptions = (stats.classes || []).map(c => `${c.grade}年${c.classroom}班`);
      this.selectedClasses = [...this.classOptions];

      // 2. 整合基礎資料與統計資料
      this.schoolResultData = (stats.classes || []).map(c => {
        // 匹配 list API 以獲取該班級的「學生總人數」
        const matchedClass = list.find(lc => lc.grade == c.grade && lc.classroom == c.classroom) || {};

        return {
          grade: c.grade,
          classroom: c.classroom,
          totalStudents: matchedClass.student_total || 0,
          participants: c.participants || 0,
          avgScore: c.avg_score || 0,
          // 儲存明細數據供彈窗使用
          highest_score: c.highest_score || 0,
          lowest_score: c.lowest_score || 0,
          students: c.students || [],
          score_distribution: c.score_distribution || {}
        };
      });
      this.updateChartData();
    },

    handleAllianceChange(val) {
      const league = this.rawStatsData.leagues.find(l => l.league_name === val);
      if (league) {
        // 總召切換聯盟時：同步清洗總召看得到的「選擇學校」下拉選單名稱
        this.schoolOptions = league.schools.map(s => ({
          id: s.school_name,
          name: (s.school_name || "").replace(/^.*?區/, '')
        }));
        this.selectedSchools = league.schools.map(s => s.school_name);
        this.updateChartData();
      }
    },

    updateChartData() {
      if (!this.rawStatsData) return;
      const categories = ['0-9', '10-19', '20-29', '30-39', '40-49', '50-59', '60-69', '70-79', '80-89', '90-99', '100'];

      let source = [];
      const allLeagues = Array.isArray(this.rawStatsData) ? this.rawStatsData : (this.rawStatsData.leagues || []);

      //  根據身分與篩選條件取得來源數據
      if (this.userRole === 'global_leader') {
        const league = allLeagues.find(l => l.league_name === this.selectedAlliance);
        if (league) {
          source = (league.schools || []).filter(s => this.selectedSchools.includes(s.school_name));
        }
      } else if (this.userRole === 'union_leader') {
        const league = allLeagues[0];
        if (league) {
          source = (league.schools || []).filter(s => this.selectedSchools.includes(s.school_name));
        }
      } else {
        source = (this.rawStatsData.classes || []).filter(c => this.selectedClasses.includes(`${c.grade}年${c.classroom}班`));
      }

      // 防呆處理：如果沒有選中任何項目，給予一個預設的空 series 以避免 ApexCharts 報錯
      if (source.length === 0) {
        this.filteredDistSeries = [{
          name: '無資料',
          data: new Array(categories.length).fill(0)
        }];
        return;
      }

      // 正常計算 series
      this.filteredDistSeries = source.map(item => ({
        name: item.school_name
          ? item.school_name.replace(/^.*?區/, '')
          : `${item.grade}年${item.classroom}班`,
        data: categories.map(k => (item.score_distribution && item.score_distribution[k]) || 0)
      }));
    },
    openClassDetail(row) {
      // 1. 設定標題
      this.dialogTitle = `${row.grade} 年級 ${row.classroom} 班 成績明細`;

      // 2. 填充上方統計指標卡片 (確保與 Template 變數名對齊)
      this.currentDetailStats = {
        participants: row.participants,
        avgScore: row.avgScore,
        highest: row.highest_score, // 修正對應
        lowest: row.lowest_score     // 修正對應
      };

      // 3. 填充左側學生清單
      this.detailListData = (row.students || []).map(s => ({
        name: s.student_name,
        classroom: `${row.grade}年${row.classroom}班`,
        score: s.score
      }));

      // 4. 填充右側分佈 (確保區間排序正確)
      this.scoreDistribution = row.score_distribution || {};

      // 5. 顯示彈窗
      this.showDetailDialog = true;
    },

  },
  async mounted() {
    // 先等待 API 取得該試卷的所有成績資料
    await this.fetchExamDetailData();

    // 資料都準備好後，初始化下拉選單的預設選項
    this.initFilterSettings();

    //  最後根據預設選項，畫出長條圖
    this.updateChartData();
  }
};
</script>

<style lang="scss" scoped>
.detail-container {
  padding: 24px;
  background-color: #F5F7FA;
  min-height: 100vh;
  margin-left: 90px;
  text-align: left;
}

.detail-header {
  @include flex-center;
  justify-content: flex-start;
  gap: 40px;
  margin-bottom: 30px;

  .back-link {
    font-weight: bold;
    color: $main-back-blue-text;
  }

  .back-link {
    font-size: 28px;
    cursor: pointer;
    transition: color 0.2s;

    &:hover {
      color: $main-green;
    }
  }

}

.detail-section {
  background: #fff;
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
      gap: 8px;

      i {
        color: $main-green;
      }
    }
  }
}

.check-result-btn {
  background-color: $main-dark-blue;
  color: white !important;

  &:hover {
    background-color: #1b9e91 !important;
  }
}


.action-btn {
  @include back-system-action-btn
}

.custom-table {
  ::v-deep {
    th {
      background-color: transparent !important;
      font-weight: bold;
      color: $main-black-text;
      border-bottom: 2px solid #F0F2F5;
    }

    .bold-score {
      font-weight: bold;
      color: $main-black-text;
      font-size: 1.1em;
    }
  }
}

.chart-wrapper {
  width: 100%;
}

.header-actions {
  @include flex-center;
  gap: 12px;
}

.teal-select {
  min-width: 400px;
}

.score-detail-dialog {
  border-radius: 20px;

  .el-dialog__header {
    display: none;
  }

  .dialog-inner {
    padding: 10px;
  }
}

.dialog-header-box {
  flex-direction: column;
  @include flex-center;
  margin-bottom: 20px;

  .exam-tag {
    padding: 5px 15px;
    border-radius: 5px;
    font-weight: bold;
    font-size: 24px;
  }

  .class-info {
    font-size: 24px;
    font-weight: bold;
  }
}

.summary-cards {
  margin-bottom: 30px;

  .stat-box {
    background: #fff;
    border: 1px solid #EBEEF5;
    border-radius: 12px;
    padding: 15px;
    text-align: center;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.05);

    .val {
      font-size: 28px;
      font-weight: bold;
      margin: 0;
    }

    .lab {
      font-size: 14px;
      color: #999;
      margin: 5px 0 0;
    }

    .green {
      color: #2ecc71;
    }

    .teal {
      color: #2A9D8F;
    }

    .gray {
      color: #606266;
    }
  }
}

.distribution-table {
  width: 100%;
  border-collapse: collapse;

  td {
    border: 1px solid #333;
    padding: 4px 10px;
    text-align: center;
    font-weight: bold;

    &.range {
      width: 60%;
    }
  }
}

.dialog-footer {
  margin-top: 30px;
  display: flex;
  justify-content: flex-end;
  gap: 15px;

  .close-btn {
    @include back-system-action-btn;
    background: #2A9D8F;
  }
}


@media (orientation: landscape) and (max-height: 767.98px) and (pointer: coarse) {
  .detail-container {
    margin-left: 0;
  }

  .section-header {
    flex-direction: column;
    align-items: self-start !important;
    gap: 8px 0;

    .header-actions {
      flex-direction: column;
      width: 100%;

      .el-select {
        width: 100%;
      }
    }
  }
}
</style>