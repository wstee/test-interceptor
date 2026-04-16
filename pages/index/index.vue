<template>
	<view class="content">
		<image class="logo" src="/static/logo.png"></image>
		<view class="text-area">
			<text class="title">{{title}}</text>
				<view class="select">
					<uni-data-select v-model="type" :localdata="types" @change="onTypeChange" mode="none" :clear="false" :wrap="false"></uni-data-select>
				</view>
			<view class="" @click="test">
				跳转
			</view>
		</view>
	</view>
</template>

<script setup>
	import { ref } from 'vue'
	const types = ref([
	    {
	        text: '全部类型',
	        value: ''
	    }
	])
	const title = ref('Hello')
	const type = ref('')
	const onTypeChange = (e) => {
	    console.log(e)
	}
	
	const test = () => {
			uni.reLaunch({
				url: '/pages/test/test'
			})
		}
</script>

<style>
	.select {
		width: 200rpx;
	}
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.logo {
		height: 200rpx;
		width: 200rpx;
		margin-top: 200rpx;
		margin-left: auto;
		margin-right: auto;
		margin-bottom: 50rpx;
	}

	.text-area {
		display: flex;
		justify-content: center;
	}

	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}
</style>
