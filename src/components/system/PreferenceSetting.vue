<template>
  <el-dialog :title="'个人偏好设置'" :visible.sync="dialogVisible" width="60%" :close-on-click-modal="false">
    <div slot="title" style="font-size: 14px; font-weight: bold; color: #606266;">
      <i class="fa fa-cog" aria-hidden="true" style="margin-right: 10px;"></i>个人偏好设置
    </div>
    
    <el-tabs v-model="activeTab" type="card">
      <!-- 列表页显示字段设置 -->
      <el-tab-pane label="列表页设置" name="list">
        <el-form :model="listSettings" label-width="120px">
          <el-form-item label="选择页面">
            <el-select v-model="selectedPage" placeholder="请选择页面" style="width: 200px;">
              <el-option
                v-for="page in pageList"
                :key="page.pageKey"
                :label="page.pageName"
                :value="page.pageKey">
              </el-option>
            </el-select>
          </el-form-item>
          
          <el-form-item label="显示字段">
            <el-checkbox-group v-model="selectedColumns">
              <el-checkbox
                v-for="column in currentColumns"
                :key="column.prop"
                :label="column.prop">
                {{ column.label }}
              </el-checkbox>
            </el-checkbox-group>
          </el-form-item>
          
          <el-form-item label="列宽设置">
            <el-table :data="columnWidths" border style="width: 100%;">
              <el-table-column prop="prop" label="字段" min-width="100"></el-table-column>
              <el-table-column prop="label" label="名称" min-width="100"></el-table-column>
              <el-table-column prop="width" label="列宽" min-width="100">
                <template slot-scope="scope">
                  <el-input-number
                    v-model="scope.row.width"
                    :min="50"
                    :max="500"
                    @change="handleWidthChange(scope.row)"
                    style="width: 100px;">
                  </el-input-number>
                </template>
              </el-table-column>
            </el-table>
          </el-form-item>
          
          <el-form-item label="默认排序">
            <el-select v-model="defaultSort.prop" placeholder="请选择排序字段" style="width: 150px;">
              <el-option
                v-for="column in currentColumns"
                :key="column.prop"
                :label="column.label"
                :value="column.prop">
              </el-option>
            </el-select>
            <el-select v-model="defaultSort.order" placeholder="排序方式" style="width: 100px; margin-left: 10px;">
              <el-option label="升序" value="ascending"></el-option>
              <el-option label="降序" value="descending"></el-option>
            </el-select>
          </el-form-item>
        </el-form>
      </el-tab-pane>
      
      <!-- 其他设置选项卡 -->
      <el-tab-pane label="系统设置" name="system">
        <el-form :model="systemSettings" label-width="120px">
          <el-form-item label="主题颜色">
            <el-color-picker v-model="systemSettings.themeColor" show-alpha></el-color-picker>
          </el-form-item>
          <el-form-item label="语言">
            <el-select v-model="systemSettings.language" placeholder="请选择语言" style="width: 150px;">
              <el-option label="中文" value="zh-CN"></el-option>
              <el-option label="English" value="en-US"></el-option>
            </el-select>
          </el-form-item>
        </el-form>
      </el-tab-pane>
    </el-tabs>
    
    <div slot="footer" style="text-align: center;">
      <el-button @click="dialogVisible = false">取消</el-button>
      <el-button type="primary" @click="saveSettings">保存设置</el-button>
    </div>
  </el-dialog>
</template>

<script>
export default {
  data() {
    return {
      dialogVisible: false,
      activeTab: 'list',
      selectedPage: '',
      pageList: [
        { pageKey: 'productList', pageName: '产品列表' },
        { pageKey: 'traderList', pageName: '商户列表' },
        { pageKey: 'userList', pageName: '用户列表' },
        { pageKey: 'roleList', pageName: '角色列表' }
      ],
      listSettings: {},
      systemSettings: {
        themeColor: '#409EFF',
        language: 'zh-CN'
      },
      selectedColumns: [],
      columnWidths: [],
      defaultSort: {
        prop: '',
        order: 'ascending'
      },
      // 页面字段配置
      pageColumns: {
        productList: [
          { prop: 'Brandname', label: '品牌', width: 100 },
          { prop: 'Producttypesname', label: '产品类别', width: 120 },
          { prop: 'Productname', label: '产品名称', width: 150 },
          { prop: 'Barcode', label: '条形码', width: 120 },
          { prop: 'Productcode', label: '产品编号', width: 120 },
          { prop: 'Rcname', label: '单位', width: 80 },
          { prop: 'Retailprice', label: '产品售价/元', width: 120 },
          { prop: 'Tradeprice', label: '供货价/元', width: 120 },
          { prop: 'Ispecial', label: '特价', width: 80 },
          { prop: 'Productparms', label: '规格参数', width: 150 }
        ],
        traderList: [
          { prop: 'Tradername', label: '商户名称', width: 150 },
          { prop: 'Tradercode', label: '商户编号', width: 120 },
          { prop: 'Traderaddress', label: '地址', width: 200 },
          { prop: 'Contactperson', label: '联系人', width: 100 },
          { prop: 'Contactphone', label: '联系电话', width: 120 },
          { prop: 'Createtime', label: '创建时间', width: 150 }
        ],
        userList: [
          { prop: 'Username', label: '用户名', width: 120 },
          { prop: 'Usertruename', label: '姓名', width: 100 },
          { prop: 'Roleidsdesc', label: '所属角色', width: 200 },
          { prop: 'Remark', label: '备注', width: 150 },
          { prop: 'Createdate', label: '创建日期', width: 150 }
        ],
        roleList: [
          { prop: 'Rolename', label: '角色名称', width: 120 },
          { prop: 'Roledesc', label: '角色描述', width: 200 },
          { prop: 'Createtime', label: '创建时间', width: 150 }
        ]
      }
    };
  },
  computed: {
    currentColumns() {
      if (this.selectedPage && this.pageColumns[this.selectedPage]) {
        return this.pageColumns[this.selectedPage];
      }
      return [];
    }
  },
  watch: {
    selectedPage(newVal) {
      this.loadSettings();
    }
  },
  methods: {
    // 打开设置对话框
    open() {
      this.dialogVisible = true;
      // 默认选择第一个页面
      if (this.pageList.length > 0) {
        this.selectedPage = this.pageList[0].pageKey;
      }
    },
    // 加载设置
    loadSettings() {
      if (!this.selectedPage) return;
      
      const user = JSON.parse(sessionStorage.getItem('twfxuser'));
      if (!user) return;
      
      const key = `preference_${user.checkName}_${this.selectedPage}`;
      const settings = JSON.parse(localStorage.getItem(key)) || {};
      
      // 加载显示字段
      this.selectedColumns = settings.columns || this.currentColumns.map(col => col.prop);
      
      // 加载列宽
      this.columnWidths = JSON.parse(JSON.stringify(this.currentColumns));
      if (settings.columnWidths) {
        this.columnWidths.forEach(col => {
          const savedCol = settings.columnWidths.find(c => c.prop === col.prop);
          if (savedCol) {
            col.width = savedCol.width;
          }
        });
      }
      
      // 加载默认排序
      this.defaultSort = settings.defaultSort || { prop: '', order: 'ascending' };
    },
    // 保存设置
    saveSettings() {
      if (!this.selectedPage) {
        this.$message.warning('请选择要设置的页面');
        return;
      }
      
      const user = JSON.parse(sessionStorage.getItem('twfxuser'));
      if (!user) {
        this.$message.error('用户未登录');
        return;
      }
      
      const settings = {
        columns: this.selectedColumns,
        columnWidths: this.columnWidths,
        defaultSort: this.defaultSort,
        updatedAt: new Date().toISOString()
      };
      
      const key = `preference_${user.checkName}_${this.selectedPage}`;
      localStorage.setItem(key, JSON.stringify(settings));
      
      this.$message.success('设置保存成功');
      this.dialogVisible = false;
      
      // 触发设置更新事件
      this.$emit('settings-updated', this.selectedPage, settings);
    },
    // 处理列宽变化
    handleWidthChange(row) {
      // 自动保存列宽变化
    },
    // 获取设置
    getSettings(pageKey) {
      const user = JSON.parse(sessionStorage.getItem('twfxuser'));
      if (!user || !pageKey) return null;
      
      const key = `preference_${user.checkName}_${pageKey}`;
      return JSON.parse(localStorage.getItem(key));
    }
  }
};
</script>

<style scoped>
.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}
.avatar-uploader .el-upload:hover {
  border-color: #409EFF;
}
.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  line-height: 178px;
  text-align: center;
}
.avatar {
  width: 178px;
  height: 178px;
  display: block;
}
</style>