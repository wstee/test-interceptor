<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
			uni.addInterceptor('navigateTo', {
				invoke(args){
					  return new Promise((resolve, reject) => {
						  setTimeout(() => {
						  console.log(args)
						  console.log("看看等不等待")
							  resolve(args)
						  }, 2000)
					  })
				}
			})
			uni.addInterceptor('reLaunch', {
				invoke(args){
					  return new Promise((resolve, reject) => {
						  setTimeout(() => {
						  console.log(args)
						  console.log("看看等不等待")
							  resolve(args)
						  }, 2000)
					  })
				}
			})
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
			uni.removeInterceptor('navigateTo')
		}
	}
</script>

<style>
	/*每个页面公共css */
</style>
