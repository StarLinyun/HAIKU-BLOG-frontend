<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div class="container_">
    <div class="container">
      <div v-if="!isRegistering" class="login" id="login">
        <h2 class="log">Register</h2>
        <form @submit.prevent="registerUser">
          <input @click="input_field" type="text" v-model="username" placeholder="username" />
          <input @click="input_field" type="text" v-model="last" placeholder="last" />
          <input @click="input_field" type="text" v-model="first" placeholder="first" />
          <input @click="input_field" type="password" v-model="password" placeholder="password" />
          <input type="submit" value="Register" />
          <div class="register_Error" v-if="register_Error">
            {{ register_Error }}
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
  
  <script>
export default {
  data() {
    return {
      username: '',
      last: '',
      first: '',
      password: '',
      register_Error: '',
      user_id: ''
    }
  },
  methods: {
    async registerUser() {
      try {
        const response = await fetch('http://localhost:3333/users', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            username: this.username,
            last_name: this.last,
            first_name: this.first,
            password: this.password
          })
        })

        if (!response.ok) {
          const errorData = await response.json()
          this.register_Error = errorData.error_message
          console.error('Error:', errorData.error_message || 'An unknown error occurred')
          throw new Error(errorData.error_message || 'Network response failed')
        }

        const data = await response.json()
        this.user_id = data.user_id
        this.$router.push({ path: '/login' })
      } catch (error) {
        console.error(error.message)
      }
    },
    input_field() {
      this.register_Error = ''
    }
  }
}
</script>
  
  <style scoped>
.register_Error {
  font-size: 12px;
  color: red;
}
.container_ {
  margin: 0;
  padding: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-image: url('../assets/img/BG.png');
  background-size: cover;
}
.login {
  width: 350px;
  height: 470px;
  padding: 20px;
  border: 2px solid rgba(255, 255, 255, 0);
  border-radius: 8px;
  background-color: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  text-align: center;
  user-select: none;
}
.Reg {
  display: flex;
  width: 350px;
  height: 470px;
  padding: 20px;
  border: 2px solid rgba(255, 255, 255, 0);
  border-radius: 8px;
  background-color: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  text-align: center;
  user-select: none;
}

.yzm_kuang {
  display: flex;
  justify-content: space-between;
  width: 315px;
  height: 37px;
  margin-bottom: 1px;
}
.yzm_hq {
  width: 20%;
}
input[type='text'],
input[type='password'],
input[type='submit'],
button,
.ver,
.up-ver {
  width: 90%;
  padding: 10px;
  margin: 0;
  margin-bottom: 10px;
  border: 1px solid #cccccc00;
  border-radius: 20px;
  box-sizing: border-box;
  transition: transform 0.3s ease, box-shadow 0.3s;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.3);
}

input[type='text']:focus,
input[type='password']:focus,
input[type='submit']:hover,
button:hover {
  transform: scale(1.1);
}
img:hover {
  transform: scale(1.1);
}
input[type='text']:not(:focus),
input[type='password']:not(:focus),
input[type='submit']:not(:hover) {
  transform: scale(1);
}
input[type='submit'],
button {
  background-color: #4397c7;
  color: rgb(255, 255, 255);
  cursor: pointer;
  margin-top: 20px;
}
button {
  background-color: #ffffff;
  color: rgb(0, 0, 0);
  margin-top: 15px;
}
.text_1 {
  color: #ffffff;
  user-select: none;
}
.text_2 {
  color: #ffffff;
  user-select: none;
}
.login_Other {
  display: flex;
  justify-content: space-between;
}
.login_Other a {
  margin: 0 20px;
}
h2 {
  color: #ffffff;
}
.Reg,
.verify {
  display: none;
}
.verify {
  display: flex;
}
.ver,
.up-ver {
  width: 50%;
}
</style>
  