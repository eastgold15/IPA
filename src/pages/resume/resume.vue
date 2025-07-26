<!-- 简历信息收集页面 -->
<route lang="json5" type="page">
{
  layout: 'default',
  style: {
    navigationBarTitleText: '简历信息收集',
  },
}
</route>

<script lang="ts" setup>
import { onMounted } from 'vue'
import { formatDate } from 'sard-uniapp'
import DatetimePickerInput from 'sard-uniapp/components/datetime-picker-input/datetime-picker-input.vue'

defineOptions({
    name: 'ResumeForm',
})

// 表单数据
const formData = ref({
    // 个人基本信息
    name: '',
    gender: '',
    birthday: '' as Date | string,
    phone: '',
    email: '',
    address: '',

    // 求职意向（支持多个）
    jobIntentions: [
        {
            jobTitle: '',
            expectedSalary: '',
            workLocation: '',
        }
    ],

    // 教育背景（支持多个）
    educations: [
        {
            school: '',
            major: '',
            degree: '',
            graduationDate: '',
            graduationDateObj: undefined as Date | undefined,
        }
    ],

    // 工作经验（支持多个）
    workExperiences: [
        {
            company: '',
            position: '',
            startDate: '',
            startDateObj: undefined as Date | undefined,
            endDate: '',
            endDateObj: undefined as Date | undefined,
            description: '',
        }
    ],

    // 技能特长（支持多个）
    skills: [
        {
            skillName: '',
            proficiency: '',
            description: '',
        }
    ],

    // 自我评价
    selfEvaluation: '',
})

// 性别选项
const genderOptions = [
    { label: '男', value: '男' },
    { label: '女', value: '女' },
]

// 学历选项
const degreeOptions = [
    { label: '高中及以下', value: '高中及以下' },
    { label: '大专', value: '大专' },
    { label: '本科', value: '本科' },
    { label: '硕士', value: '硕士' },
    { label: '博士', value: '博士' },
]

// 当前步骤
const currentStep = ref(0)
const steps = [
    { title: '基本信息', icon: '👤' },
    { title: '求职意向', icon: '🎯' },
    { title: '教育背景', icon: '🎓' },
    { title: '工作经验', icon: '💼' },
    { title: '技能评价', icon: '⭐' },
]

// 表单验证
const validateCurrentStep = () => {
    switch (currentStep.value) {
        case 0:
            return formData.value.name && formData.value.phone && formData.value.email
        case 1:
            return formData.value.jobIntentions.some(item => item.jobTitle && item.workLocation)
        case 2:
            return formData.value.educations.some(item => item.school && item.major)
        case 3:
            return true // 工作经验可选
        case 4:
            return formData.value.skills.some(item => item.skillName) && formData.value.selfEvaluation
        default:
            return false
    }
}

// 添加求职意向
const addJobIntention = () => {
    formData.value.jobIntentions.push({
        jobTitle: '',
        expectedSalary: '',
        workLocation: '',
    })
}

// 删除求职意向
const removeJobIntention = (index: number) => {
    if (formData.value.jobIntentions.length > 1) {
        formData.value.jobIntentions.splice(index, 1)
    }
}

// 添加教育背景
const addEducation = () => {
    formData.value.educations.push({
        school: '',
        major: '',
        degree: '',
        graduationDate: '',
        graduationDateObj: undefined as Date | undefined,
    })
}

// 删除教育背景
const removeEducation = (index: number) => {
    if (formData.value.educations.length > 1) {
        formData.value.educations.splice(index, 1)
    }
}

// 添加工作经验
const addWorkExperience = () => {
    formData.value.workExperiences.push({
        company: '',
        position: '',
        startDate: '',
        startDateObj: undefined as Date | undefined,
        endDate: '',
        endDateObj: undefined as Date | undefined,
        description: '',
    })
}

// 删除工作经验
const removeWorkExperience = (index: number) => {
    if (formData.value.workExperiences.length > 1) {
        formData.value.workExperiences.splice(index, 1)
    }
}

// 添加技能
const addSkill = () => {
    formData.value.skills.push({
        skillName: '',
        proficiency: '',
        description: '',
    })
}

// 删除技能
const removeSkill = (index: number) => {
    if (formData.value.skills.length > 1) {
        formData.value.skills.splice(index, 1)
    }
}

// 下一步
const nextStep = () => {
    if (!validateCurrentStep()) {
        uni.showToast({
            title: '请完善当前步骤信息',
            icon: 'none',
        })
        return
    }

    if (currentStep.value < steps.length - 1) {
        currentStep.value++
    }
}

// 上一步
const prevStep = () => {
    if (currentStep.value > 0) {
        currentStep.value--
    }
}

// 跳转到指定步骤
const goToStep = (stepIndex: number) => {
    // 只能跳转到已完成的步骤或下一步
    if (stepIndex <= currentStep.value || stepIndex === currentStep.value + 1) {
        // 如果是跳转到下一步，需要验证当前步骤
        if (stepIndex === currentStep.value + 1) {
            if (!validateCurrentStep()) {
                uni.showToast({
                    title: '请完善当前步骤信息',
                    icon: 'none',
                })
                return
            }
        }
        currentStep.value = stepIndex
    }
}

// 提交表单
const submitForm = () => {
    if (!validateCurrentStep()) {
        uni.showToast({
            title: '请完善所有必填信息',
            icon: 'none',
        })
        return
    }

    uni.showModal({
        title: '提交成功',
        content: '您的简历信息已成功提交！',
        showCancel: false,
        success: () => {
            // 这里可以添加提交到服务器的逻辑
            console.log('简历数据:', formData.value)
        },
    })
}

// 初始化日期对象
onMounted(() => {
    // 如果已有日期字符串，转换为Date对象
    if (formData.value.birthday) {
        formData.value.birthday = new Date(formData.value.birthday)
    }

    // 初始化教育背景日期
    formData.value.educations.forEach(education => {
        if (education.graduationDate) {
            education.graduationDateObj = new Date(education.graduationDate)
        }
    })

    // 初始化工作经验日期
    formData.value.workExperiences.forEach(experience => {
        if (experience.startDate) {
            experience.startDateObj = new Date(experience.startDate)
        }
        if (experience.endDate) {
            experience.endDateObj = new Date(experience.endDate)
        }
    })
})

// 技能熟练度选项
const proficiencyOptions = [
    { label: '初级', value: '初级' },
    { label: '中级', value: '中级' },
    { label: '高级', value: '高级' },
    { label: '专家', value: '专家' },
]

onLoad(() => {
    console.log('简历信息收集页面加载完成')
})
</script>

<template>
    <view class="min-h-screen bg-gray-50">
        <!-- 步骤指示器 -->
        <view class="bg-white mx-4 mt-4 rounded-lg p-4 shadow-sm">
            <view class="flex justify-between items-center">
                <view v-for="(step, index) in steps" :key="index" class="flex flex-col items-center flex-1"
                    @click="goToStep(index)">
                    <view
                        class="w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold mb-1 cursor-pointer"
                        :class="index <= currentStep ? 'bg-blue-500 text-white' : 'bg-gray-200 text-gray-500'">
                        <text>{{ index + 1 }}</text>
                    </view>
                    <text class="text-xs text-center" :class="index <= currentStep ? 'text-blue-500' : 'text-gray-400'">
                        {{ step.title }}
                    </text>
                </view>
            </view>
        </view>

        <!-- 表单内容 -->
        <view class="px-4 py-4">
            <!-- 基本信息 -->
            <view v-if="currentStep === 0" class="bg-white rounded-lg p-4 shadow-sm">
                <view class="text-lg font-bold mb-4 text-gray-800">👤 基本信息</view>

                <view class="space-y-4">
                    <view class="form-item">
                        <text class="form-label">姓名 *</text>
                        <input v-model="formData.name" class="form-input" placeholder="请输入您的姓名" :maxlength="20" />
                    </view>

                    <view class="form-item">
                        <text class="form-label">性别</text>
                        <picker :range="genderOptions" range-key="label"
                            @change="(e) => formData.gender = genderOptions[e.detail.value].value">
                            <view class="form-input flex justify-between items-center">
                                <text :class="formData.gender ? 'text-gray-800' : 'text-gray-400'">
                                    {{ formData.gender || '请选择性别' }}
                                </text>
                                <text class="text-gray-400">></text>
                            </view>
                        </picker>
                    </view>

                    <view class="form-item">
                        <text class="form-label">出生日期</text>
                        <sar-datetime-picker-input v-model="formData.birthday" title="请选择出生日期" placeholder="请选择出生日期"
                            clearable type="yMd" @change="(date) => { formData.birthday = date ?? '' }" />
                    </view>

                    <view class="form-item">
                        <text class="form-label">手机号 *</text>
                        <input v-model="formData.phone" class="form-input" placeholder="请输入手机号" type="number"
                            :maxlength="11" />
                    </view>

                    <view class="form-item">
                        <text class="form-label">邮箱 *</text>
                        <input v-model="formData.email" class="form-input" placeholder="请输入邮箱地址" />
                    </view>

                    <view class="form-item">
                        <text class="form-label">现居地址</text>
                        <input v-model="formData.address" class="form-input" placeholder="请输入现居地址" />
                    </view>
                </view>
            </view>

            <!-- 求职意向 -->
            <view v-if="currentStep === 1" class="bg-white rounded-lg p-4 shadow-sm">
                <view class="mb-4">
                    <view class="text-lg font-bold text-gray-800">🎯 求职意向</view>
                </view>

                <view v-for="(intention, index) in formData.jobIntentions" :key="index" class="mb-4 last:mb-0">
                    <!-- 求职意向卡片容器 -->
                    <view class="border border-gray-200 rounded-lg p-4 bg-gray-50">
                        <view v-if="formData.jobIntentions.length > 1" class="flex items-center justify-between mb-3">
                            <text class="text-sm font-medium text-blue-600">求职意向 {{ index + 1 }}</text>
                            <text class="i-ep:delete text-sm text-red" @click="removeJobIntention(index)"
                                title="删除"></text>
                        </view>

                        <view class="space-y-4">
                            <view class="form-item">
                                <text class="form-label">期望职位 *</text>
                                <input v-model="intention.jobTitle" class="form-input" placeholder="请输入期望职位" />
                            </view>

                            <view class="form-item">
                                <text class="form-label">期望薪资</text>
                                <input v-model="intention.expectedSalary" class="form-input" placeholder="请输入期望薪资范围" />
                            </view>

                            <view class="form-item">
                                <text class="form-label">工作地点 *</text>
                                <input v-model="intention.workLocation" class="form-input" placeholder="请输入期望工作地点" />
                            </view>
                        </view>
                    </view>
                </view>

                <!-- 添加求职意向按钮 -->
                <button class="w-full h-10 bg-blue-500 text-white rounded-lg flex items-center justify-center mt-4"
                    @click="addJobIntention">
                    <text class="mr-2">+</text>
                    <text>添加求职意向</text>
                </button>
            </view>

            <!-- 教育背景 -->
            <view v-if="currentStep === 2" class="bg-white rounded-lg p-4 shadow-sm">
                <view class="mb-4">
                    <view class="text-lg font-bold text-gray-800">🎓 教育背景</view>
                </view>

                <view v-for="(education, index) in formData.educations" :key="index" class="mb-4 last:mb-0">
                    <!-- 教育背景卡片容器 -->
                    <view class="border border-gray-200 rounded-lg p-4 bg-gray-50">
                        <view v-if="formData.educations.length > 1" class="flex items-center justify-between mb-3">
                            <text class="text-sm font-medium text-green-600">教育背景 {{ index + 1 }}</text>
                            <text class="i-ep:delete text-sm text-red" @click="removeEducation(index)"
                                title="删除"></text>
                        </view>

                        <view class="space-y-4">
                            <view class="form-item">
                                <text class="form-label">学校名称 *</text>
                                <input v-model="education.school" class="form-input" placeholder="请输入学校名称" />
                            </view>

                            <view class="form-item">
                                <text class="form-label">专业 *</text>
                                <input v-model="education.major" class="form-input" placeholder="请输入专业名称" />
                            </view>

                            <view class="form-item">
                                <text class="form-label">学历</text>
                                <picker :range="degreeOptions" range-key="label"
                                    @change="(e) => education.degree = degreeOptions[e.detail.value].value">
                                    <view class="form-input flex justify-between items-center">
                                        <text :class="education.degree ? 'text-gray-800' : 'text-gray-400'">
                                            {{ education.degree || '请选择学历' }}
                                        </text>
                                        <text class="text-gray-400">></text>
                                    </view>
                                </picker>
                            </view>

                            <view class="form-item">
                                <text class="form-label">毕业时间</text>
                                <datetime-picker-input v-model="education.graduationDateObj" title="请选择毕业时间"
                                    placeholder="请选择毕业时间" type="yMd" outlet-format="YYYY-MM-DD" clearable
                                    @change="(date) => { education.graduationDate = date ? formatDate(date, 'YYYY-MM-DD') : '' }" />
                            </view>
                        </view>
                    </view>
                </view>

                <!-- 添加教育背景按钮 -->
                <button class="w-full h-10 bg-blue-500 text-white rounded-lg flex items-center justify-center mt-4"
                    @click="addEducation">
                    <text class="mr-2">+</text>
                    <text>添加教育背景</text>
                </button>
            </view>

            <!-- 工作经验 -->
            <view v-if="currentStep === 3" class="bg-white rounded-lg p-4 shadow-sm">
                <view class="mb-4">
                    <view class="text-lg font-bold text-gray-800">💼 工作经验</view>
                </view>

                <view v-for="(experience, index) in formData.workExperiences" :key="index" class="mb-4 last:mb-0">
                    <!-- 工作经验卡片容器 -->
                    <view class="border border-gray-200 rounded-lg p-4 bg-gray-50">
                        <view v-if="formData.workExperiences.length > 1" class="flex items-center justify-between mb-3">
                            <text class="text-sm font-medium text-purple-600">工作经验 {{ index + 1 }}</text>
                            <text class="i-ep:delete text-sm text-red" @click="removeWorkExperience(index)"
                                title="删除"></text>
                        </view>

                        <view class="space-y-4">
                            <view class="form-item">
                                <text class="form-label">公司名称</text>
                                <input v-model="experience.company" class="form-input" placeholder="请输入公司名称（应届生可不填）" />
                            </view>

                            <view class="form-item">
                                <text class="form-label">职位</text>
                                <input v-model="experience.position" class="form-input" placeholder="请输入职位名称" />
                            </view>

                            <view class="flex space-x-2">
                                <view class="form-item flex-1">
                                    <text class="form-label">开始时间</text>
                                    <datetime-picker-input v-model="experience.startDateObj" title="请选择开始时间"
                                        placeholder="开始时间" type="yMd" outlet-format="YYYY-MM-DD" clearable
                                        @change="(date) => { experience.startDate = date ? formatDate(date, 'YYYY-MM-DD') : '' }" />
                                </view>

                                <view class="form-item flex-1">
                                    <text class="form-label">结束时间</text>
                                    <datetime-picker-input v-model="experience.endDateObj" title="请选择结束时间"
                                        placeholder="结束时间" type="yMd" outlet-format="YYYY-MM-DD" clearable
                                        @change="(date) => { experience.endDate = date ? formatDate(date, 'YYYY-MM-DD') : '' }" />
                                </view>
                            </view>

                            <view class="form-item">
                                <text class="form-label">工作描述</text>
                                <textarea v-model="experience.description" class="form-textarea"
                                    placeholder="请简要描述工作内容和成就" :maxlength="500" />
                            </view>
                        </view>
                    </view>
                </view>

                <!-- 添加工作经验按钮 -->
                <button class="w-full h-10 bg-blue-500 text-white rounded-lg flex items-center justify-center mt-4"
                    @click="addWorkExperience">
                    <text class="mr-2">+</text>
                    <text>添加工作经验</text>
                </button>
            </view>

            <!-- 技能评价 -->
            <view v-if="currentStep === 4" class="bg-white rounded-lg p-4 shadow-sm">
                <view class="text-lg font-bold mb-4 text-gray-800">⭐ 技能与评价</view>

                <view class="space-y-6">
                    <!-- 技能特长部分 -->
                    <view>
                        <view class="mb-4">
                            <text class="text-base font-medium text-gray-700">技能特长 *</text>
                        </view>

                        <view v-for="(skill, index) in formData.skills" :key="index" class="mb-4 last:mb-0">
                            <!-- 技能卡片容器 -->
                            <view class="border border-gray-200 rounded-lg p-4 bg-gray-50">
                                <view v-if="formData.skills.length > 1" class="flex items-center justify-between mb-3">
                                    <text class="text-sm font-medium text-orange-600">技能 {{ index + 1 }}</text>
                                    <text class="i-ep:delete text-sm text-red" @click="removeSkill(index)"
                                        title="删除"></text>
                                </view>

                                <view class="space-y-3">
                                    <view class="form-item">
                                        <text class="form-label">技能名称 *</text>
                                        <input v-model="skill.skillName" class="form-input"
                                            placeholder="如：JavaScript、Photoshop等" />
                                    </view>

                                    <view class="form-item">
                                        <text class="form-label">熟练程度</text>
                                        <picker :range="proficiencyOptions" range-key="label"
                                            @change="(e) => skill.proficiency = proficiencyOptions[e.detail.value].value">
                                            <view class="form-input flex justify-between items-center">
                                                <text :class="skill.proficiency ? 'text-gray-800' : 'text-gray-400'">
                                                    {{ skill.proficiency || '请选择熟练程度' }}
                                                </text>
                                                <text class="text-gray-400">></text>
                                            </view>
                                        </picker>
                                    </view>

                                    <view class="form-item">
                                        <text class="form-label">技能描述</text>
                                        <textarea v-model="skill.description" class="form-textarea"
                                            placeholder="请简要描述该技能的应用经验" :maxlength="200" />
                                    </view>
                                </view>
                            </view>
                        </view>

                        <!-- 添加技能按钮 -->
                        <button
                            class="w-full h-10 bg-blue-500 text-white rounded-lg flex items-center justify-center mt-4"
                            @click="addSkill">
                            <text class="mr-2">+</text>
                            <text>添加技能特长</text>
                        </button>
                    </view>

                    <!-- 自我评价部分 -->
                    <view>
                        <view class="mb-4">
                            <text class="text-base font-medium text-gray-700">自我评价 *</text>
                        </view>
                        <textarea v-model="formData.selfEvaluation" class="form-textarea"
                            placeholder="请简要描述您的个人特点、优势和职业目标" :maxlength="500" />
                    </view>
                </view>
            </view>
        </view>

        <!-- 底部操作按钮 -->
        <view class="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 p-4 flex space-x-3">
            <button v-if="currentStep > 0" class="flex-1 h-12 bg-gray-200 text-gray-700 rounded-lg" @click="prevStep">
                上一步
            </button>
            <button v-if="currentStep < steps.length - 1" class="flex-1 h-12 bg-blue-500 text-white rounded-lg"
                @click="nextStep">
                下一步
            </button>
            <button v-if="currentStep === steps.length - 1" class="flex-1 h-12 bg-green-500 text-white rounded-lg"
                @click="submitForm">
                提交简历
            </button>
        </view>
    </view>
</template>

<style scoped>
/* 表单样式 */
.form-item {
    @apply mb-4;
}

.form-label {
    @apply block text-sm font-medium text-gray-700 mb-2;
}

.form-input {
    @apply w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent;
}

.form-textarea {
    @apply w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent min-h-20 resize-none;
}
</style>