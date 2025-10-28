<template>
  <div id="app">
    <header class="navbar">
      <div class="bg_container">
        <div class="container">
          <div class="brand_">
            <h1 class="brand">HAIKU BLOG</h1>
          </div>
          <nav class="login_register">
            <div class="investigation_">
              <div class="investigation__">
                <div class="investigation_svg" v-if="svg_isElementVisible" @click="svg">
                  <svg
                    fill="#1A1A1A"
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                    id="investigation_svg"
                  >
                    <path
                      d="M15.5 14h-.79l-.28-.27A6.471 6.471 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"
                    ></path>
                  </svg>
                </div>
                <div class="input_showSuggestions">
                  <input
                    autocomplete="off"
                    ref="inputField"
                    type="text"
                    id="investigation"
                    v-model="query"
                    @keydown.enter="onEnter"
                    @click="svg"
                    @input="fetchSuggestions"
                    @blur="handleBlur"
                    @focus="showSuggestions = true"
                  />
                  <div v-if="showSuggestions && suggestions.length" class="suggestions">
                    <div
                      v-for="user in suggestions"
                      :key="user.user_id"
                      class="suggestion-item"
                      @click="selectSuggestion(user.user_id)"
                    >
                      {{ user.username }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="top_button">
              <div class="login_register_" id="register_" v-if="loginStatus == false">
                <router-link to="/register" id="register">REGISTER</router-link>
              </div>
              <div class="login_register_" id="login_" v-if="loginStatus == false">
                <router-link to="/login" id="login">LOGIN</router-link>
              </div>
              <div class="login_register_" id="login_" v-if="loginStatus == true">
                <router-link to="/home" id="login">ME</router-link>
              </div>
              <div class="login_register_" id="login_" v-if="loginStatus == true">
                <router-link to="/blog" id="login" @click="logout()">LOGOUT</router-link>
              </div>
            </div>
          </nav>
        </div>
        <div class="kaiku_bg">
          <div class="kaiku_">
            <h1 class="kaiku">The sun is low now.</h1>
            <h1 class="kaiku">Our shadows are giants.</h1>
            <h1 class="kaiku">Soon all will be shadow.</h1>
          </div>
        </div>
      </div>
    </header>
    <div class="posts_">
      <div class="posts__">
        <div class="posts">
          <div class="post" v-for="item in items" :key="item.post_id">
            <h1 class="post_title"></h1>
            <p class="author">@{{ item.author.username }}</p>
            &nbsp;
            <span>({{ item.author.first_name }} {{ item.author.last_name }})</span>
            <div class="post_text">
              {{ item.text }}
              <div class="Publication_time_svg">
                <p class="Publication_time">Published: {{ formatDate(item.timestamp) }}</p>
                <div class="like_svg" @click="toggleLike(item.post_id)">
                  <svg
                    v-if="!checkLikes(item)"
                    fill="#000000"
                    width="20px"
                    height="20px"
                    viewBox="0 0 24 24"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <path
                      d="M2,22H18.644a3.036,3.036,0,0,0,3-2.459l1.305-7a2.962,2.962,0,0,0-.637-2.439A3.064,3.064,0,0,0,19.949,9H15.178V5c0-2.061-2.113-3-4.076-3a1,1,0,0,0-1,1c0,1.907-.34,3.91-.724,4.284L6.593,10H2a1,1,0,0,0-1,1V21A1,1,0,0,0,2,22ZM8,11.421l2.774-2.7c.93-.907,1.212-3.112,1.3-4.584.542.129,1.109.38,1.109.868v5a1,1,0,0,0,1,1h5.771a1.067,1.067,0,0,1,.824.38.958.958,0,0,1,.21.8l-1.3,7A1.036,1.036,0,0,1,18.644,20H8ZM3,12H6v8H3Z"
                    />
                  </svg>
                  <svg
                    v-if="checkLikes(item)"
                    fill="#000000"
                    width="20px"
                    height="20px"
                    viewBox="0 0 24 24"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <path
                      d="M3,21a1,1,0,0,1-1-1V12a1,1,0,0,1,1-1H6V21ZM19.949,10H14.178V5c0-2-3.076-2-3.076-2s0,4-1.026,5C9.52,8.543,8.669,10.348,8,11V21H18.644a2.036,2.036,0,0,0,2.017-1.642l1.3-7A2.015,2.015,0,0,0,19.949,10Z"
                    />
                  </svg>
                </div>
              </div>
            </div>
            <div class="likes">
              <span v-if="item.likes.length > 0">likes:</span>
              <ul>
                <li
                  class="author_li"
                  v-for="like in item.likes"
                  :key="like.user_id"
                  @click="goToAuthorProfile(like.user_id)"
                >
                  @{{ like.username }}
                </li>
              </ul>
            </div>
            <hr />
          </div>
        </div>
      </div>
      <div class="user">
        <hr class="hr_1" />
        <div class="user_title">{{ user_title }}</div>
        <hr class="hr_1" />
        <div class="first_name" v-if="them_first_name !== 0 || them_last_name !== 0">
          {{ them_first_name }} {{ them_last_name }}
        </div>
        <div class="figure">
          <img src="../assets/img/figure.png" alt="" id="figure_" />
        </div>
        <div class="Note">Do not go gentle into that good night.</div>
        <hr class="hr_1" />
        <div @click="toggleFollow" class="follow_button" :style="buttonStyle">
          {{ isFollowed_text }}
        </div>
      </div>
    </div>
  </div>
</template>
    <script>
export default {
  name: 'BlogComponent',
  data() {
    return {
      items: [],
      user_title: 'About Them',
      username: '',
      first_name: '',
      last_name: '',
      them_first_name: '',
      them_last_name: '',
      hasRefreshed: false,
      svg_isElementVisible: 1,
      query: '',
      suggestions: [],
      showSuggestions: false,
      isFollowed: null,
      isFollowed_text: '',
      following: [],
      loginStatus: false,
      buttonStyle: {}
    }
  },
  methods: {
    toggleLike(post_id) {
      if (!Array.isArray(this.items)) {
        console.error('Items is not defined or is not an array')
        return
      }

      const item = this.items.find((i) => i.post_id === post_id)
      if (!item) {
        console.error(`Post with id ${post_id} not found`)
        return
      }

      const user = {
        user_id: this.currentUserId,
        first_name: this.first_name,
        last_name: this.last_name,
        username: this.username
      }

      if (this.checkLikes(item)) {
        this.unlike_post(post_id).then(() => {
          item.likes = item.likes.filter((like) => like.user_id !== this.currentUserId)
          console.log(item.likes)
        })
      } else {
        this.like_post(post_id).then(() => {
          item.likes.push(user)
          console.log(item.likes)
        })
      }
    },
    async like_post(post_id) {
      const token = this.getCookie('Token')
      try {
        const response = await fetch(`http://localhost:3333/posts/${post_id}/like`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-authorization': `${token}`
          }
        })

        if (response.ok) {
          console.log('Like successful')
          return true
        } else {
          console.error('Like failed')
          return false
        }
      } catch (error) {
        console.error('Error during like:', error)
        return false
      }
    },

    async unlike_post(post_id) {
      const token = this.getCookie('Token')
      try {
        const response = await fetch(`http://localhost:3333/posts/${post_id}/like`, {
          method: 'DELETE',
          headers: {
            'Content-Type': 'application/json',
            'X-authorization': `${token}`
          }
        })

        if (response.ok) {
          console.log('Unlike successful')
          return true
        } else {
          console.error('Unlike failed')
          return false
        }
      } catch (error) {
        console.error('Error during unlike:', error)
        return false
      }
    },

    checkLikes(item) {
      return item.likes && item.likes.some((like) => like.user_id === this.currentUserId)
    },
    parseJwt(token) {
      const base64Url = token.split('.')[1]
      const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/')
      const jsonPayload = decodeURIComponent(
        atob(base64)
          .split('')
          .map(function (c) {
            return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)
          })
          .join('')
      )

      return JSON.parse(jsonPayload)
    },
    async checkFollowingStatus() {
      const userId = this.$route.params.id
      await this.get_my()
      this.isFollowed = this.following.some((user) => user.user_id === parseInt(userId))

      if (this.isFollowed) {
        this.isFollowed_text = 'Following'
        this.buttonStyle = { color: 'rgb(0, 0, 0)' }
      } else {
        this.isFollowed_text = 'Follow'
        this.buttonStyle = { backgroundColor: 'rgba(0, 119, 255, 1)', color: 'rgb(255, 255, 255)' }
      }
    },
    async get_my() {
      try {
        const token = this.getCookie('Token')
        const user_id = this.parseJwt(token).user_id
        if (!token) {
          console.error('Token not found, unable to authenticate')
          return
        }

        const response = await fetch(`http://localhost:3333/users/${user_id}`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json'
          }
        })

        if (!response.ok) {
          throw new Error(`Network response is not okay, status code: ${response.status}`)
        }

        const data = await response.json()
        this.username = data.username
        this.first_name = data.first_name
        this.last_name = data.last_name
        this.following = data.following
      } catch (error) {
        console.error('Failed to retrieve data:', error)
      }
    },

    login_status() {
      if (this.getCookie('Token')) {
        this.loginStatus = true
        const token = this.getCookie('Token')
        this.currentUserId = this.parseJwt(token).user_id
        this.get_my()
      }
    },
    getCookie(name) {
      let nameEQ = name + '='
      let ca = document.cookie.split(';')
      for (let i = 0; i < ca.length; i++) {
        let c = ca[i].trim()
        if (c.indexOf(nameEQ) == 0) {
          let value = decodeURIComponent(c.substring(nameEQ.length, c.length))
          return value.replace(/^['"]|['"]$/g, '')
        }
      }
      return null
    },
    async toggleFollow() {
      if (this.isFollowed) {
        await this.unfollowUser()
      } else {
        await this.followUser()
      }
      this.checkFollowingStatus()
    },
    async followUser() {
      const userId = this.$route.params.id
      const token = this.getCookie('Token')
      console.log(userId)

      console.log(token)

      const url = `http://localhost:3333/users/${userId}/follow`

      try {
        const response = await fetch(url, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'x-authorization': `${token}`
          }
        })
        if (!response.ok) {
          throw new Error('Network response is not okay')
        }

        this.message = 'Follow successful!'
      } catch (error) {
        this.message = 'Failed to follow, please try again.'
        console.error(error)
      }
    },

    async unfollowUser() {
      const userId = this.$route.params.id
      const token = this.getCookie('Token')
      console.log(userId)
      console.log(token)

      const url = `http://localhost:3333/users/${userId}/follow`

      try {
        const response = await fetch(url, {
          method: 'DELETE',
          headers: {
            'Content-Type': 'application/json',
            'x-authorization': `${token}`
          }
        })
        if (!response.ok) {
          throw new Error('Network response is not okay')
        }

        this.message = 'Unfollow successful!'
      } catch (error) {
        this.message = 'Failed to unfollow, please try again.'
        console.error(error)
      }
    },

    logout() {
      const token = this.getCookie('Token')
      fetch('http://localhost:3333/logout', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-authorization': `${token}`
        }
      })
        .then((response) => {
          if (response.ok) {
            console.log('Logout successful')
            this.loginStatus = false
          } else {
            console.error('Logout failed')
          }
        })
        .catch((error) => {
          console.error('Error during logout:', error)
        })
      document.cookie = 'Token=; Max-Age=-99999999; path=/'
    },
    async fetchSuggestions() {
      if (this.query) {
        try {
          const response = await fetch(
            `http://localhost:3333/search?q=${encodeURIComponent(this.query)}`,
            {
              method: 'GET',
              headers: {
                'Content-Type': 'application/json'
              }
            }
          )

          if (!response.ok) {
            throw new Error(`Network response is not okay, status code: ${response.status}`)
          }

          const data = await response.json()
          this.suggestions = data
          this.showSuggestions = true
        } catch (error) {
          console.error('Failed to retrieve data:', error)
          this.suggestions = []
          this.showSuggestions = false
        }
      } else {
        this.suggestions = []
        this.showSuggestions = false
      }
    },
    selectSuggestion(userId) {
      console.log(userId)

      this.goToAuthorProfile(userId)
      this.query = ''
      this.suggestions = []
      this.showSuggestions = false
    },
    svg() {
      this.svg_isElementVisible = 0
      this.$refs.inputField.focus()
    },
    handleBlur() {
      if (this.query === '') {
        this.svg_isElementVisible = true
      }
    },
    onEnter() {
      if (this.suggestions.length > 0) {
        this.selectSuggestion(this.suggestions[0].user_id)
      } else {
        alert('User not found!')
      }
    },
    goToAuthorProfile(userId) {
      this.refreshPage()
      this.$router.push({ path: `/blog_user/${userId}` })
    },
    async get_user(user_id) {
      try {
        const response = await fetch(`http://localhost:3333/users/${user_id}`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json'
          }
        })

        if (!response.ok) {
          throw new Error(`Network response is not okay, status code: ${response.status}`)
        }

        const data = await response.json()
        this.items = data.posts
        this.them_first_name = data.first_name
        this.them_last_name = data.last_name
      } catch (error) {
        console.error('Failed to retrieve data:', error)
      }
    },
    formatDate(timestamp) {
      const date = new Date(timestamp)
      return date.toLocaleString()
    },
    refreshPage() {
      if (this.hasRefreshed) {
        return
      }

      this.hasRefreshed = true

      setTimeout(() => {
        window.location.reload()
      }, 20)
    },
    handlePopState() {
      this.refreshPage()
    }
  },
  mounted() {
    window.addEventListener('popstate', this.handlePopState)
    this.get_user(this.$route.params.id)
    this.login_status()
    this.checkFollowingStatus()
  },
  created() {
    this.get_user(this.$route.params.id)
    this.checkFollowingStatus
  }
}
</script>
    
  <style scoped>
.top_button {
  width: 100%;
  display: flex;
  justify-content: space-between;
}
.follow_button {
  background-color: rgba(0, 119, 255, 0.1);
  width: 105px;
  display: flex;
  margin: 0;
  padding: 3px;
  border: 1px solid rgb(0, 119, 255);
  color: rgb(0, 0, 0);
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  justify-content: center;
  transition: background-color 0.3s, color 0.3s, transform 0.2s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.follow_button:hover {
  background-color: rgba(0, 119, 255, 0.3);
  color: rgb(0, 0, 0);
}

.follow_button:active {
  transform: scale(0.95);
  transition: transform 0.1s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.investigation__ {
  position: relative;
  width: 300px;
}
.like_svg {
  padding: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  color: white;
  border-radius: 15px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.like_svg:hover {
  background-color: #86a8cd;
}

.like_svg:active {
  background-color: #94bae3;
}
.Publication_time_svg {
  display: flex;
  align-items: center;
}

.Publication_time {
  width: 300px;
}
input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
.suggestions {
  border-top: none;
  border-bottom-left-radius: 4px;
  border-bottom-right-radius: 4px;
  position: absolute;
  border: 1px solid rgba(204, 204, 204, 0.2);
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  z-index: 1000;
  width: 233.34px;
  max-height: 200px;
  overflow-y: auto;
  scrollbar-width: none;
}

.suggestion-item {
  padding: 10px;
  cursor: pointer;
}

.suggestion-item:hover {
  background: rgba(255, 255, 255, 0.3);
}
ul {
  display: grid;
  justify-items: start;
}
.author {
  display: inline-block;
  color: rgb(0, 0, 255);
  text-decoration: none;
  cursor: pointer;
}
.author_li {
  display: inline-block;
  color: rgb(0, 0, 255);
  text-decoration: none;
  cursor: pointer;
}

.author:hover {
  color: rgb(0, 0, 139);
}

#investigation_svg {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 20px;
}

#investigation_svg :not(:hover) {
  transform: translateY(0);
}
#investigation :not(:hover) {
  transform: translateY(0);
}

#investigation:hover {
  border-color: rgba(255, 255, 255, 1);
  box-shadow: 0 0 5px rgba(0, 123, 255, 0.2);
}
#investigation {
  width: 100%;
  background-color: rgba(255, 255, 255, 0.1);
  border: none;
  color: rgba(255, 255, 255);
  font-size: 16px;
  padding: 10px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
  border-radius: 5px;
  transition: border-color 0.4s ease, box-shadow 0.2s ease, transform 0.4s ease;
}
.investigation__ {
  position: relative;
  display: flex;
  align-items: center;
}
.investigation_ {
  width: 300px;
  display: flex;
  align-items: center;
}
.user {
  width: 200px;
}
.Note {
  font-style: italic;
  font-size: 12px;
  color: rgb(79, 79, 79);
}
.first_name {
  margin-top: 15px;
  margin-bottom: 15px;
}
.hr_1 {
  margin-top: 15px;
  margin-bottom: 15px;
}
.posts_ {
  display: flex;
  justify-content: space-around;
  margin-top: 20px;
}
#figure_ {
  height: 150px;
}
.posts {
  width: 700px;
}
.kaiku_bg {
  display: flex;
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.kaiku_ {
  margin-left: 280px;
  width: 500px;
  display: flex;
  flex-direction: column;
}
.kaiku {
  font-weight: 400;
  font-family: 'DancingScript', sans-serif;
  color: rgba(255, 255, 255);
}
.brand_ {
  user-select: none;
  display: flex;
  margin-left: 40px;
}
.brand {
  color: rgba(255, 255, 255);
}
.bg_container {
  display: flex;
  flex-direction: column;
  background-image: url('../assets/img/BG.png');
  height: 600px;
  background-size: cover;
  background-repeat: no-repeat;
}

.container {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  backdrop-filter: blur(10px);
  background-color: rgba(255, 255, 255, 0.1);
}

.login_register_ {
  height: 30px;
  display: flex;
  justify-content: center;
  flex-direction: column;
}

.navbar {
  display: flex;
  flex-direction: column;
}

.login_register {
  align-items: center;
  width: 450px;
  display: flex;
  justify-content: space-between;
  margin-right: 40px;
}
#login,
#register {
  padding: 2px;
  border: 1px solid transparent;
  border-radius: 5px;
  user-select: none;
  color: rgba(255, 255, 255);
  font-size: 16px;
  text-decoration: none;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  transition: border-color 0.4s ease, box-shadow 0.2s ease, transform 0.4s ease;
}

#login:hover,
#register:hover {
  transform: translateY(-5px);
  border-color: rgba(255, 255, 255, 1);
  box-shadow: 0 0 8px rgba(0, 123, 255, 0.2);
}

#login:not(:hover),
#register:not(:hover) {
  transform: translateY(0);
}
</style>
    