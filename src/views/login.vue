<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div class="container_">
    <div class="container">
      <div v-if="!isRegistering" class="login" id="login">
        <h2 class="log">Login</h2>
        <form @submit.prevent="handleLogin">
          <input
            @click="input_field"
            type="text"
            v-model="username"
            placeholder="username"
            required
          />
          <input
            @click="input_field"
            type="password"
            v-model="password"
            placeholder="password"
            required
          />
          <input
            @click="input_field"
            type="submit"
            :value="loading ? 'Logging in...' : 'Login'"
            :disabled="loading"
          />
        </form>
        <router-link to="/register">
          <button @click="toggleRegister">Register</button>
        </router-link>
        <div class="errorMessage">
          <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
        </div>
        <p class="text_1">or</p>
        <hr class="hr_" />
        <p class="login_Other">
          <a href="https://github.com"><img src="../assets/img/github.png" alt="github" /></a>
          <a href="https://google.com"><img src="../assets/img/google.png" alt="google" /></a>
          <a href="https://microsoft.com">
            <img src="../assets/img/microsoft.png" alt="microsoft" />
          </a>
        </p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: '',
      password: '',
      isRegistering: false,
      loading: false,
      errorMessage: ''
    }
  },
  methods: {
    toggleRegister() {
      this.isRegistering = !this.isRegistering
    },

    async handleLogin() {
      this.loading = true
      this.errorMessage = ''

      try {
        const token = await this.loginUser()
        this.handleSuccessfulLogin(token)
      } catch (error) {
        this.handleError(error)
      } finally {
        this.loading = false
      }
    },

    async loginUser() {
      const response = await fetch('http://localhost:3333/login', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          username: this.username,
          password: this.password
        })
      })

      if (!response.ok) {
        const errorData = await response.json()
        throw new Error(errorData.error_message || 'An error occurred.')
      }

      const data = await response.json()
      return data.session_token
    },

    handleSuccessfulLogin(token) {
      console.log(token)
      document.cookie = `Token=${encodeURIComponent(JSON.stringify(token))}; max-age=${
        7 * 24 * 60 * 60
      }; path=/`

      this.$router.push({ path: '/home' })
    },

    input_field() {
      this.errorMessage = ''
    },

    handleError(error) {
      this.errorMessage = error.message || 'An error occurred. Please try again.'
    }
  }
}
</script>

<style scoped>
.errorMessage {
  height: 16px;
}
.error-message {
  margin: 0;
  font-size: 12px;
  color: red;
}
.hr_ {
  width: 310px;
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
