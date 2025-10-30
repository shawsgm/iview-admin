<template>
  <div>
    <Card>
      <!-- 自定义搜索栏，去掉下拉列表 -->
      <div class="search-con search-con-top" slot="extra">
        <Input clearable placeholder="输入关键字搜索" class="search-input" v-model="searchValue" @on-change="handleSearch"/>
        <Button @click="handleSearch" class="search-btn" type="primary"><Icon type="search"/>&nbsp;&nbsp;搜索</Button>
      </div>
      
      <!-- 表格组件 -->
      <tables ref="tables" editable v-model="pagedData" :columns="columns" @on-delete="handleDelete" @on-edit="handleEdit"/>
      
      <!-- 分页组件 -->
      <div style="margin-top: 10px; display: flex; justify-content: flex-end; align-items: center;">
        <Button style="margin-right: auto;" type="primary" @click="exportExcel">导出为Csv文件</Button>
        <Page 
          :total="tableData.length" 
          :current="currentPage" 
          :page-size="pageSize" 
          show-total 
          show-elevator 
          show-sizer 
          @on-change="handlePageChange" 
          @on-page-size-change="handlePageSizeChange"
        />
      </div>
    </Card>
  </div>
</template>

<script>
import Tables from '_c/tables'
import { getTableData } from '@/api/data'
export default {
  name: 'tables_page',
  components: {
    Tables
  },
  data () {
    return {
      columns: [
        { title: 'Name', key: 'name', sortable: true },
        { title: 'Email', key: 'email', editable: true },
        { title: 'Create-Time', key: 'createTime' },
        {
          title: 'Handle',
          key: 'handle',
          button: [
            // 编辑按钮 - 放在最前面
            (h, params, vm) => {
              return h('Button', {
                props: {
                  type: 'primary',
                  size: 'small'
                },
                on: {
                  'click': () => {
                    vm.$emit('on-edit', params)
                  }
                }
              }, '编辑'),
            },
            // 删除按钮
            (h, params, vm) => {
              return h('Poptip', {
                props: {
                  confirm: true,
                  title: '你确定要删除吗?'
                },
                on: {
                  'on-ok': () => {
                    vm.$emit('on-delete', params)
                    vm.$emit('input', params.tableData.filter((item, index) => index !== params.row.initRowIndex))
                  }
                }
              }, [
                h('Button', '删除')
              ])
            }
          ]
        }
      ],
      tableData: [],
      // 分页相关数据
      currentPage: 1,
      pageSize: 10,
      pagedData: [],
      // 搜索相关
      searchValue: ''
    }
  },
  methods: {
    handleDelete (params) {
      console.log('删除操作:', params)
      // 更新原数据
      this.tableData = this.tableData.filter((item, index) => index !== params.row.initRowIndex)
      // 重新计算分页
      this.updatePagedData()
    },
    handleEdit (params) {
      console.log('编辑操作:', params)
      // 这里可以打开编辑对话框或跳转到编辑页面
      // 示例：
      this.$Modal.confirm({
        title: '编辑确认',
        content: `确定要编辑 ${params.row.name} 的信息吗？`,
        onOk: () => {
          // 编辑逻辑
          console.log('开始编辑:', params.row)
        }
      })
    },
    exportExcel () {
      this.$refs.tables.exportCsv({
        filename: `table-${(new Date()).valueOf()}.csv`
      })
    },
    // 分页处理
    handlePageChange (page) {
      this.currentPage = page
      this.updatePagedData()
    },
    handlePageSizeChange (size) {
      this.pageSize = size
      this.currentPage = 1
      this.updatePagedData()
    },
    // 更新分页数据
    updatePagedData () {
      const start = (this.currentPage - 1) * this.pageSize
      const end = start + this.pageSize
      this.pagedData = this.tableData.slice(start, end)
    },
    // 搜索功能
    handleSearch () {
      if (!this.searchValue.trim()) {
        this.updatePagedData()
        return
      }
      
      // 搜索逻辑：在所有列中查找包含搜索值的行
      const filteredData = this.tableData.filter(row => {
        return Object.values(row).some(value => 
          String(value).toLowerCase().includes(this.searchValue.toLowerCase())
        )
      })
      
      // 更新分页数据
      const start = (this.currentPage - 1) * this.pageSize
      const end = start + this.pageSize
      this.pagedData = filteredData.slice(start, end)
    }
  },
  mounted () {
    getTableData().then(res => {
      this.tableData = res.data
      // 初始化分页数据
      this.updatePagedData()
    })
  }
}
</script>

<style>

</style>
