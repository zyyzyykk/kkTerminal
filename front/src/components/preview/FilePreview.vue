<template>
  <div v-resizable="{ maxWidthRate: 1 }" >
    <el-dialog
        v-model="DialogVisible"
        width="80%"
        :modal="false"
        modal-class="kk-dialog-class"
        body-class="kk-body-class-12"
        :before-close="closeDialog"
        align-center
        draggable
    >
      <template #title>
        <div class="kk-flex no-select kk-header-class" >
          <FileIcons :style="{display: 'flex', alignItems: 'center'}" :name="fileName" :width="25" :height="25" :isFolder="false" />
          <div class="ellipsis" style="margin: 0 5px; font-size: larger; line-height: 22px;" >{{ modifyTag + fileName }}</div>
        </div>
      </template>
      <div style="margin-top: -28px;" ></div>
      <div v-show="previewInfo.preview === 'editor'" class="kk-flex ellipsis no-select no-scrollbar" style="margin-bottom: 5px; overflow-x: scroll !important; line-height: 22px;" >
        <div class="kk-flex" >
          <div>{{ $t('编码') }}</div>
          <div style="width: 15px;" >{{ $t('：') }}</div>
          <div class="kk-flex" >
            <el-tag size="small" type="info" style="margin-right: 5px;" >{{ $t('打开') }}</el-tag>
            <el-dropdown size="small" hide-timeout="300" >
              <span class="a-link" >{{ openEncode }}<el-icon class="el-icon--right" ><arrow-down /></el-icon></span>
              <template #dropdown>
                <el-dropdown-menu>
                  <template v-for="(item,index) in encodeSet" :key="index" >
                    <el-dropdown-item class="no-select" @click="changeEncode(0, item)" >{{ item }}</el-dropdown-item>
                  </template>
                </el-dropdown-menu>
              </template>
            </el-dropdown>
          </div>
          <div class="kk-flex" >
            <el-tag size="small" type="info" style="margin-left: 10px; margin-right: 5px;" >{{ $t('保存') }}</el-tag>
            <el-dropdown size="small" hide-timeout="300" >
              <span class="a-link" >{{ saveEncode }}<el-icon class="el-icon--right" ><arrow-down /></el-icon></span>
              <template #dropdown>
                <el-dropdown-menu>
                  <template v-for="(item,index) in encodeSet" :key="index" >
                    <el-dropdown-item class="no-select" @click="changeEncode(1, item)" >{{ item }}</el-dropdown-item>
                  </template>
                </el-dropdown-menu>
              </template>
            </el-dropdown>
          </div>
        </div>
        <div style="margin-right: 20px;" ></div>
        <div class="kk-flex" >
          <div>{{ $t('模式') }}</div>
          <div style="width: 15px;" >{{ $t('：') }}</div>
          <el-dropdown size="small" hide-timeout="300" >
            <span class="a-link" >{{ mode }}<el-icon class="el-icon--right" ><arrow-down /></el-icon></span>
            <template #dropdown>
              <el-dropdown-menu>
                <template v-for="(item,index) in modeSet" :key="index" >
                  <el-dropdown-item class="no-select" @click="setMode(item)" >{{ item }}</el-dropdown-item>
                </template>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
        <div style="margin-right: 20px;" ></div>
        <div class="kk-flex" >
          <div>{{ $t('缩进') }}</div>
          <div style="width: 15px;" >{{ $t('：') }}</div>
          <div><el-input-number :style="{width: '80px'}" size="small" v-model="indent" :min="2" :max="4" step="2" :step-strictly="true" @change="setIndent" /></div>
        </div>
        <div style="margin-right: 20px;" ></div>
        <div class="kk-flex" >
          <div>{{ $t('字号') }}</div>
          <div style="width: 15px;" >{{ $t('：') }}</div>
          <div>
            <el-input-number :style="{width: '100px'}" size="small" v-model="fontSize" :min="12" :max="20" step="2" :step-strictly="true" @change="setFontSize" >
              <template #suffix>
                <span>px</span>
              </template>
            </el-input-number>
          </div>
        </div>
        <div style="margin-right: 20px;" ></div>
        <div class="kk-flex" >
          <el-button size="small" type="primary" @click="doCopy" >
            <el-icon class="el-icon--left" ><DocumentCopy /></el-icon>{{ $t('复制') }}
          </el-button>
        </div>
        <div style="margin-right: 20px;" ></div>
        <div style="flex: 1;" ></div>
        <div class="kk-flex hover-class" @click="initText" >
          <el-icon style="font-size: 18px;" ><Refresh /></el-icon>
          <div style="margin-left: 5px;" >{{ $t('刷新') }}</div>
        </div>
      </div>
      <div :element-loading-text="$t('加载中...')" v-loading="loading" style="width: 100%; height: 60vh; position: relative; margin-bottom: 10px;" >
        <AceEditor class="preview" v-show="!loading && previewInfo.preview === 'editor'" ref="codeEditorRef" @handleChange="handleChange" @handleSave="handleSave" ></AceEditor>
        <iframe id="imgPreview" class="preview" v-if="!loading && previewInfo.preview === 'iframe' && previewUrl" :src="previewUrl" ></iframe>
        <audio controls class="preview" v-if="!loading && previewInfo.preview === 'audio' && previewUrl" >
          <source :src="previewUrl" :type="previewInfo.type" >
        </audio>
        <video controls class="preview" v-if="!loading && previewInfo.preview === 'video' && previewUrl" >
          <source :src="previewUrl" :type="previewInfo.type" >
        </video>
        <div style="position: absolute; top: 0; right: 30px;" v-if="!loading && previewInfo.preview === 'iframe' && previewInfo.type !== 'application/pdf' && previewInfo.type !== 'text/html' && previewUrl" >
          <el-input-number :style="{width: '105px'}" size="small" v-model="percentage" :min="20" :max="200" step="10" :step-strictly="true" @change="setPercentage" >
            <template #suffix>
              <span>%</span>
            </template>
          </el-input-number>
        </div>
      </div>
      <div style="margin-top: -13px;" ></div>
    </el-dialog>
  </div>
</template>

<script>
import { ref } from "vue";
import AceEditor from "@/components/common/AceEditor";
import { request } from "@/utils/Request";
import browser from "@/utils/Browser";
import { ElMessage } from "element-plus";
import { previewFileInfo } from "@/components/preview/FileSuffix";
import { changeStr2 } from "@/utils/String";
import { getUrlParams } from "@/utils/Url";
import { encodeStrToArray, decodeArrayToStr } from "@/components/preview/Encode";
import { ArrowDown, DocumentCopy, Refresh } from "@element-plus/icons-vue";
import FileIcons from "file-icons-vue";
import i18n from "@/locales/i18n";

export default {
  name: 'FilePreview',
  components: {
    AceEditor,
    FileIcons,
    ArrowDown,
    DocumentCopy,
    Refresh,
  },
  setup(props, context) {

    const DialogVisible = ref(false);
    const loading = ref(false);

    const modifyTag = ref('');
    const fileName = ref('');
    const fileUrl = ref('');

    const previewInfo = ref({
      preview: 'editor',
      type: 'text',
    });
    const previewUrl = ref('');

    const codeEditorRef = ref();

    const jqXHR = ref(null);

    const initText = async (config={}) => {
      loading.value = true;
      reset();
      const url = fileUrl.value;
      previewInfo.value = previewFileInfo(fileName.value);
      initEncode(url);
      if(config) {
        if(config.encode) openEncode.value = config.encode;
        if(config.mode) mode.value = config.mode;
        if(config.indent) indent.value = config.indent;
        if(config.size) fontSize.value = config.size;
      }
      jqXHR.value = request({
        url: url,
        method: 'GET',
        xhrFields: {
          responseType: 'arraybuffer'
        },
        data: {
          trigger: 'editor',
        },
        dataFilter(resp) {
          return resp;
        },
        success(resp) {
          if(url === fileUrl.value) {
            // 文件可预览
            if(previewInfo.value.preview !== 'editor') {
              const blob = new Blob([resp], {type: previewInfo.value.type});
              if(previewUrl.value) URL.revokeObjectURL(previewUrl.value);
              previewUrl.value = URL.createObjectURL(blob);
              percentage.value = 100;
              imgHeight.value = -1;
            }
            else {
              const content = decodeArrayToStr(new Uint8Array(resp), openEncode.value);
              initEditor(content);
              setIndent();
              setFontSize();
            }
            modifyTag.value = '';
            loading.value = false;
          }
        },
        error() {
          if(url === fileUrl.value) {
            ElMessage({
              message: i18n.global.t('文件加载失败'),
              type: 'error',
              grouping: true,
            });
            reset();
            closeDialog();
          }
        }
      });
      await jqXHR.value;
    };

    const handleChange = () => {
      modifyTag.value = '*';
    };

    const handleSave = (content) => {
      if(modifyTag.value !== '*') return;
      context.emit('doSave', fileName.value, fileUrl.value, encodeStrToArray(content, (saveEncode.value || "UTF-8")));
      modifyTag.value = '';
    };

    // 编码
    const openEncode = ref('');
    const saveEncode = ref('');
    const encodeSet = ref(['UTF-8', 'GBK', 'ISO-8859-1', 'WINDOWS-1252']);
    const initEncode = (url) => {
      const urlParams = getUrlParams(url);
      const serverEncode = (urlParams.sshKey ? changeStr2(urlParams.sshKey.split('-')[1]) : 'UTF-8').toUpperCase();
      encodeSet.value = ['UTF-8', 'GBK', 'ISO-8859-1', 'WINDOWS-1252'];
      // 服务器编码不在默认编码集中
      if(!encodeSet.value.map(item => item.toUpperCase()).includes(serverEncode)) encodeSet.value.unshift(serverEncode);
      // 设置编码
      if(!openEncode.value) openEncode.value = serverEncode;
      if(!saveEncode.value) saveEncode.value = serverEncode;
    };
    const changeEncode = (type, encode) => {
      // 打开编码
      if(type === 0) {
        if(openEncode.value === encode) return;
        if(!loading.value) initText();
        openEncode.value = encode;
        saveEncode.value = encode;        // 默认同一编码格式保存
        DialogVisible.value = true;
      }
      // 保存编码
      else if(type === 1) {
        saveEncode.value = encode;
        modifyTag.value = '*';
      }
    };

    // 语言模式
    const mode = ref('AUTO');
    const modeSet = ref(['AUTO', 'XML', 'BASH', 'JSON']);
    const setMode = (type) => {
      if(mode.value === type) return;
      mode.value = type;
      codeEditorRef.value.setLanguage((mode.value === 'AUTO') ? fileName.value : ("kk." + mode.value));
    };
    const initEditor = (content) => {
      codeEditorRef.value.setValue(content);
      codeEditorRef.value.setLanguage((mode.value === 'AUTO') ? fileName.value : ("kk." + mode.value));
    };

    // 缩进
    const indent = ref(4);
    const setIndent = () => {
      codeEditorRef.value.setTabSize(indent.value);
    };

    // 编辑器字号
    const fontSize = ref(14);
    const setFontSize = () => {
      codeEditorRef.value.setFontSize(fontSize.value);
    };

    // 图片百分比
    const percentage = ref(100);
    const imgHeight = ref(-1);
    const getIframeImg = () => {
      const iframe = document.getElementById('imgPreview');
      const iframeDoc = iframe.contentDocument || iframe.contentWindow.document;
      return iframeDoc.querySelector('img');
    };
    const setPercentage = () => {
      const iframeImg = getIframeImg();
      if(imgHeight.value === -1) imgHeight.value = iframeImg.height;
      iframeImg.height = (imgHeight.value * percentage.value) / 100;
    };

    // 复制
    const doCopy = async () => {
      const content = codeEditorRef.value.getValue();
      if(!(content && content.length > 0)) {
        ElMessage({
          message: i18n.global.t('内容为空'),
          type: 'warning',
          grouping: true,
          repeatNum: Number.MIN_SAFE_INTEGER,
        });
        return;
      }
      await browser.navigator.clipboard.writeText(content);
      ElMessage({
        message: i18n.global.t('复制成功'),
        type: 'success',
        grouping: true,
        repeatNum: Number.MIN_SAFE_INTEGER,
      });
    };

    // 重置
    const reset = (deep=false) => {
      if(deep) {
        fileName.value = '';
        fileUrl.value = '';
        loading.value = false;
      }
      if(codeEditorRef.value) codeEditorRef.value.reset();
      modifyTag.value = '';
      previewInfo.value = {
        preview: 'editor',
        type: 'text',
      };
      if(previewUrl.value) {
        URL.revokeObjectURL(previewUrl.value);
        previewUrl.value = '';
      }
      if(jqXHR.value) {
        jqXHR.value.abort();
        jqXHR.value = null;
      }
      openEncode.value = '';
      saveEncode.value = '';
      encodeSet.value = ['UTF-8', 'GBK', 'ISO-8859-1', 'WINDOWS-1252'];
      mode.value = 'AUTO';
      // indent.value = 4;
      // fontSize.value = 14;
      percentage.value = 100;
      imgHeight.value = -1;
    };

    // 关闭
    const closeDialog = (done) => {
      browser.setTimeout(() => {
        reset(true);
      }, 400);
      DialogVisible.value = false;
      if(done) done();
    };

    return {
      DialogVisible,
      initText,
      loading,
      fileName,
      fileUrl,
      previewInfo,
      previewUrl,
      codeEditorRef,
      modifyTag,
      handleChange,
      handleSave,
      openEncode,
      saveEncode,
      changeEncode,
      encodeSet,
      initEncode,
      mode,
      modeSet,
      setMode,
      initEditor,
      indent,
      setIndent,
      fontSize,
      setFontSize,
      percentage,
      imgHeight,
      setPercentage,
      doCopy,
      closeDialog,
      reset,
    }
  }
}
</script>

<style scoped>
.kk-flex {
  display: flex;
  align-items: center;
}

.hover-class:hover {
  color: #409eff;
  cursor: pointer;
}

.preview {
  width: 100%;
  height: 100%;
}
</style>
