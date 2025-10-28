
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
                    fill="black"
                    focusable="false"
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
              <div class="login_register_" id="login_" v-if="loginStatus == false">
                <router-link to="/blog" id="login">BLOG</router-link>
              </div>
              <div class="login_register_" id="login_" v-if="loginStatus == false">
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
    <div class="posts_top">
      <div class="tabs">
        <div
          id="tab_me"
          class="tab"
          :class="{ active: isActiveTab('my') }"
          @click="selectTab('my')"
        >
          My
        </div>
        <div
          id="tab_follow"
          class="tab"
          :class="{ active: isActiveTab('follow') }"
          @click="selectTab('follow')"
        >
          Following
        </div>
        <div
          id="tab_edit"
          class="tab"
          :class="{ active: isActiveTab('edit') }"
          @click="selectTab('edit')"
        >
          Edit
        </div>
        <div
          id="tab_draft"
          class="tab"
          :class="{ active: isActiveTab('draft') }"
          @click="selectTab('draft')"
        >
          Drafts
        </div>
        <div class="indicator" :style="{ transform: `translateX(${indicatorPosition}px)` }"></div>
      </div>

      <div class="posts_" v-if="activeTab === 'draft'">
        <div class="posts__">
          <div class="editor">
            <textarea
              @focus="
                () => {
                  this.statusMessage = ''
                }
              "
              spellcheck="false"
              class="input-box"
              v-model="content"
              placeholder="Enter your content..."
            ></textarea>
            <div v-if="1" class="StatusMessage">{{ statusMessage }}</div>
            <div class="editor_button">
              <button class="editor_button_" @click="updateDraft()">Update Draft</button>

              <button class="editor_button_" @click="publish">Publish</button>
            </div>
          </div>
          <div class="posts">
            <div class="post" v-for="item in drafts" :key="item.draft_id">
              <div class="post_title_">
                <br />
                <div class="dropdown" @click.stop="toggleDropdown_draft(item.draft_id)">
                  <div class="three-dots">⋮</div>
                  <div v-if="isOpen_draft[item.draft_id]" class="dropdown-menu">
                    <ul>
                      <li @click="handleOptionClick_draft('edit', item.content, item.draft_id)">
                        Edit
                      </li>
                      <li
                        class="delete-option"
                        @click="handleOptionClick_draft('delete', null, item.draft_id)"
                      >
                        Delete
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
              <div class="post_text">
                {{ item.content }}
              </div>
              <hr />
            </div>
          </div>
        </div>

        <div class="user">
          <hr class="hr_1" />
          <div class="user_title">ABOUT ME</div>
          <hr class="hr_1" />
          <div class="first_name" v-if="first_name || last_name">
            {{ first_name }} {{ last_name }}
          </div>
          <div class="figure">
            <img src="../assets/img/figure.png" alt="User Figure" id="figure_" />
          </div>
          <div class="Note">Do not go gentle into that good night.</div>
          <hr class="hr_1" />
        </div>
      </div>

      <div class="posts_" v-if="activeTab === 'edit'">
        <div class="posts__">
          <div class="editor">
            <textarea
              @focus="
                () => {
                  this.statusMessage = ''
                }
              "
              spellcheck="false"
              class="input-box"
              v-model="content"
              placeholder="Enter your content..."
            ></textarea>
            <div v-if="1" class="StatusMessage">{{ statusMessage }}</div>
            <div class="editor_button">
              <button class="editor_button_" @click="saveToDraft">Save to draft</button>
              <button class="editor_button_" @click="updatePost">Update</button>
            </div>
          </div>

          <div class="posts">
            <div class="post" v-for="item in my_items" :key="item.post_id">
              <h1 class="post_title">{{ item.title }}</h1>
              <div class="post_title_">
                <div>
                  <p class="author" @click="goToAuthorProfile(item.author.user_id)">
                    @{{ item.author.username }}
                  </p>
                  &nbsp;
                  <span>({{ item.author.first_name }} {{ item.author.last_name }})</span>
                </div>
                <div class="dropdown" @click.stop="toggleDropdown(item.post_id)">
                  <div class="three-dots">⋮</div>
                  <div v-if="isOpen[item.post_id]" class="dropdown-menu">
                    <ul>
                      <li @click="handleOptionClick('edit', item.text, item.post_id)">Edit</li>
                      <li
                        class="delete-option"
                        @click="handleOptionClick('delete', null, item.post_id)"
                      >
                        Delete
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
              <div class="post_text">
                {{ item.text }}
                <p class="Publication_time">Published: {{ formatDate(item.timestamp) }}</p>
              </div>

              <div class="likes">
                <span v-if="item.likes.length > 0">likes:</span>
                <ul>
                  <li v-for="like in item.likes" :key="like.user_id">
                    @{{ like.username }} ({{ like.first_name }} {{ like.last_name }})
                  </li>
                </ul>
              </div>
              <hr />
            </div>
          </div>
        </div>

        <div class="user">
          <hr class="hr_1" />
          <div class="user_title">ABOUT ME</div>
          <hr class="hr_1" />
          <div class="first_name" v-if="first_name || last_name">
            {{ first_name }} {{ last_name }}
          </div>
          <div class="figure">
            <img src="../assets/img/figure.png" alt="User Figure" id="figure_" />
          </div>
          <div class="Note">Do not go gentle into that good night.</div>
          <hr class="hr_1" />
        </div>
      </div>

      <div class="posts_" v-if="activeTab === 'my'">
        <div class="posts__">
          <div class="editor">
            <textarea
              @focus="
                () => {
                  this.statusMessage = ''
                }
              "
              spellcheck="false"
              class="input-box"
              v-model="content"
              placeholder="Enter your content..."
            ></textarea>
            <div v-if="1" class="StatusMessage">{{ statusMessage }}</div>
            <div class="editor_button">
              <button class="editor_button_" @click="saveToDraft">Save to draft</button>
              <button class="editor_button_" @click="publish">Publish</button>
            </div>
          </div>
          <div class="posts">
            <div class="post" v-for="item in my_items" :key="item.post_id">
              <h1 class="post_title"></h1>
              <p class="author" @click="goToAuthorProfile(item.author.user_id)">
                @{{ item.author.username }}
              </p>
              &nbsp;
              <span>({{ item.author.first_name }} {{ item.author.last_name }})</span>
              <div class="post_text">
                {{ item.text }}
                <p class="Publication_time">Published: {{ formatDate(item.timestamp) }}</p>
              </div>
              <div class="likes">
                <span v-if="item.likes.length > 0">likes:</span>
                <ul>
                  <li v-for="like in item.likes" :key="like.user_id">
                    @{{ like.username }} ({{ like.first_name }} {{ like.last_name }})
                  </li>
                </ul>
              </div>
              <hr />
            </div>
          </div>
        </div>
        <div class="user">
          <hr class="hr_1" />
          <div class="user_title">ABOUT ME</div>
          <hr class="hr_1" />
          <div class="first_name" v-if="first_name !== 0 || last_name !== 0">
            {{ first_name }} {{ last_name }}
          </div>
          <div class="figure">
            <img src="../assets/img/figure.png" alt="" id="figure_" />
          </div>
          <div class="Note">Do not go gentle into that good night.</div>
          <hr class="hr_1" />
        </div>
      </div>
      <div class="posts_" v-if="activeTab === 'follow'">
        <div class="posts__">
          <div class="posts">
            <div class="post" v-for="item in items" :key="item.post_id">
              <h1 class="post_title"></h1>
              <p class="author" @click="goToAuthorProfile(item.author.user_id)">
                @{{ item.author.username }}
              </p>
              &nbsp;
              <span>({{ item.author.first_name }} {{ item.author.last_name }})</span>
              <div class="post_text">
                {{ item.text }}
                <p class="Publication_time">Published: {{ formatDate(item.timestamp) }}</p>
              </div>
              <div class="likes">
                <span v-if="item.likes.length > 0">likes:</span>
                <ul>
                  <li v-for="like in item.likes" :key="like.user_id">
                    @{{ like.username }} ({{ like.first_name }} {{ like.last_name }})
                  </li>
                </ul>
              </div>
              <hr />
            </div>
          </div>
        </div>
        <div class="user">
          <hr class="hr_1" />
          <div class="user_title">ABOUT ME</div>
          <hr class="hr_1" />
          <div class="first_name" v-if="first_name !== 0 || last_name !== 0">
            {{ first_name }} {{ last_name }}
          </div>
          <div class="figure">
            <img src="../assets/img/figure.png" alt="" id="figure_" />
          </div>
          <div class="Note">Do not go gentle into that good night.</div>
          <hr class="hr_1" />
        </div>
      </div>
    </div>
  </div>
</template>
    <script>
export default {
  name: 'HOMEomponent',
  data() {
    return {
      set_draftId: null,
      set_postId: null,
      user_id: '',
      activeTab: 'my',
      indicatorPosition: 0,
      last_name: '',
      first_name: '',
      items: [],
      my_items: [],
      username: '',
      hasRefreshed: false,
      svg_isElementVisible: 1,
      query: '',
      suggestions: [],
      showSuggestions: false,
      loginStatus: false,
      likeStatus: false,
      currentUserId: null,
      content: '',
      statusMessage: '',
      isOpen: {},
      drafts: [],
      isOpen_draft: {}
    }
  },
  methods: {
    toggleDropdown_draft(draftId) {
      this.isOpen_draft[draftId] = !this.isOpen_draft[draftId]
    },
    handleOptionClick_draft(action, content, draftId) {
      if (action === 'edit') {
        this.content = content
        this.set_draftId = draftId
      } else if (action === 'delete') {
        this.deleteDraft(draftId)
      }
      this.isOpen_draft[draftId] = false
    },
    toggleDropdown(postId) {
      try {
        this.isOpen[postId] = !this.isOpen[postId]
      } catch (error) {
        console.error(`Error toggling dropdown for post ${postId}:`, error)
      }
    },
    handleOptionClick(action, text, postId) {
      if (action === 'edit') {
        this.content = text
        this.set_postId = postId
      } else if (action === 'delete') {
        this.DeletePost(postId)
      }
      this.isOpen[postId] = false
    },

    async DeletePost(post_id) {
      const token = this.getCookie('Token')
      if (!token) {
        alert('Authorization token not found')
        return
      }

      try {
        const response = await fetch(`http://localhost:3333/posts/${post_id}`, {
          method: 'DELETE',
          headers: {
            'Content-Type': 'application/json',
            'X-Authorization': token
          }
        })
        if (!response.ok) {
          const err = await response.json()
          this.statusMessage = err.error || 'Deletion failed'
          throw new Error(err.error || 'Request failed')
        }
        this.my_items = this.my_items.filter((post) => post.post_id !== post_id)
      } catch (error) {
        console.error('Deletion failed:', error.message)
        alert(`An error occurred: ${error.message}`)
      }
    },

    async updatePost() {
      const token = this.getCookie('Token')
      const body = JSON.stringify({
        text: this.content || ''
      })
      try {
        const response = await fetch(`http://localhost:3333/posts/${this.set_postId}`, {
          method: 'PATCH',
          headers: {
            'Content-Type': 'application/json',
            'X-Authorization': token
          },
          body: body
        })

        if (!response.ok) {
          const err = await response.json()
          this.statusMessage = err.error
          throw new Error(err.error)
        }

        window.location.reload()
      } catch (error) {
        console.error('Update failed:', error.message)
        alert(`An error occurred: ${error.message}`)
      }
    },

    retrieveDraft() {
      const token = this.getCookie('Token')
      const user_id = this.parseJwt(token).user_id
      const savedDrafts = localStorage.getItem(`draft_${user_id}`)
      if (savedDrafts) {
        this.drafts = JSON.parse(savedDrafts)
        console.log(this.drafts)
      }
    },

    updateDraft() {
      const token = this.getCookie('Token')
      const user_id = this.parseJwt(token).user_id

      if (!this.content || this.content.trim() === '') {
        this.statusMessage = 'Content cannot be empty!'
        return
      }

      const existingDrafts = localStorage.getItem(`draft_${user_id}`)
      let draftsArray = existingDrafts ? JSON.parse(existingDrafts) : []

      const cleanedContent = this.content.replace(/\n/g, ' ').trim()

      const draftIndex = draftsArray.findIndex((draft) => draft.draft_id === this.set_draftId)
      if (draftIndex !== -1) {
        draftsArray[draftIndex].content = cleanedContent
        this.drafts[draftIndex].content = cleanedContent
        localStorage.setItem(`draft_${user_id}`, JSON.stringify(draftsArray))
      } else {
        this.statusMessage = 'Draft not found!'
      }
    },

    saveToDraft() {
      const token = this.getCookie('Token')
      const user_id = this.parseJwt(token).user_id

      if (!this.content || this.content.trim() === '') {
        this.statusMessage = 'Content cannot be empty!'
        return
      }

      const existingDrafts = localStorage.getItem(`draft_${user_id}`)
      let draftsArray = existingDrafts ? JSON.parse(existingDrafts) : []

      const newDraftId =
        draftsArray.length > 0 ? Math.max(...draftsArray.map((draft) => draft.draft_id)) + 1 : 1

      const cleanedContent = this.content.replace(/\n/g, ' ').trim()

      const newDraft = { draft_id: newDraftId, content: cleanedContent }

      draftsArray.push(newDraft)
      this.drafts.push(newDraft)

      localStorage.setItem(`draft_${user_id}`, JSON.stringify(draftsArray))

      this.draftContent = cleanedContent
    },
    publish() {
      const token = this.getCookie('Token')

      const body = JSON.stringify({
        text: this.content || ''
      })

      fetch('http://localhost:3333/posts', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Authorization': token
        },
        body: body
      })
        .then((response) => {
          if (response.ok) {
            window.location.reload()
          } else {
            return response.json().then((err) => {
              this.statusMessage = err.error
            })
          }
        })
        .catch((error) => {
          console.error('Publishing failed:', error)
        })
    },

    deleteDraft(draftId) {
      const token = this.getCookie('Token')
      const user_id = this.parseJwt(token).user_id

      const existingDrafts = localStorage.getItem(`draft_${user_id}`)
      let draftsArray = existingDrafts ? JSON.parse(existingDrafts) : []

      draftsArray = draftsArray.filter((draft) => draft.draft_id !== draftId)

      this.drafts = this.drafts.filter((draft) => draft.draft_id !== draftId)

      localStorage.setItem(`draft_${user_id}`, JSON.stringify(draftsArray))

      alert('Draft has been deleted!')
    },
    handleBlur() {
      if (this.query === '') {
        this.svg_isElementVisible = true
      }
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
    onEnter() {
      if (this.suggestions.length > 0) {
        this.selectSuggestion(this.suggestions[0].user_id)
      } else {
        alert('User not found!')
      }
    },
    svg() {
      this.svg_isElementVisible = 0
      this.$refs.inputField.focus()
    },
    goToAuthorProfile(userId) {
      this.$router.push({ path: `/blog_user/${userId}` })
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
          } else {
            console.error('Logout failed')
          }
        })
        .catch((error) => {
          console.error('Error during logout:', error)
        })
      document.cookie = 'Token=; Max-Age=-99999999; path=/'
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
        this.my_items = data.posts.reverse()
        this.first_name = data.first_name
        this.last_name = data.last_name
      } catch (error) {
        console.error('Failed to retrieve data:', error)
      }
    },
    async feed() {
      try {
        const token = this.getCookie('Token')
        const user_id = this.parseJwt(token).user_id
        if (!token) {
          console.error('Token not found, unable to authenticate')
          return
        }

        const response = await fetch('http://localhost:3333/feed', {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-authorization': `${token}`
          }
        })

        if (!response.ok) {
          throw new Error(`Network response is not okay, status code: ${response.status}`)
        }

        const data = await response.json()
        this.items = data.filter((post) => post.author.user_id !== user_id)
      } catch (error) {
        console.error('Failed to retrieve data:', error)
      }
    },

    formatDate(timestamp) {
      const date = new Date(timestamp)
      return date.toLocaleString()
    },
    selectTab(tab) {
      const tabPositions = {
        my: 0,
        follow: 102,
        edit: 195,
        draft: 270
      }

      this.activeTab = tab
      this.indicatorPosition = tabPositions[tab] || 0
    },

    isActiveTab(tab) {
      return this.activeTab === tab
    }
  },
  mounted() {
    this.feed()
    this.get_my()
    this.retrieveDraft()
  }
}
</script>
    
  <style scoped>
.input_showSuggestions {
  position: relative;
  margin-left: -20px;
}
.top_button {
  display: flex;
}
.delete-option {
  color: red;
}
.dropdown {
  user-select: none;
  position: relative;
  display: inline-block;
}

.three-dots {
  cursor: pointer;
  font-size: 24px;
}

.dropdown-menu {
  border-radius: 8px;
  position: absolute;
  top: 32px;
  right: 2px;
  background-color: white;
  border: 1px solid #ccc;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  z-index: 100;
}

.dropdown-menu ul {
  width: 80px;
  list-style: none;
  padding: 0;
  margin: 0;
  border-radius: 8px;
  background-color: white;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
}

.dropdown-menu li {
  padding: 10px 15px;
  cursor: pointer;
}

.dropdown-menu li:hover {
  background-color: #f0f0f0;
  border-radius: 8px;
}
.post_title_ {
  display: flex;
  align-items: center;
  flex-direction: row;
  justify-content: space-between;
}
.StatusMessage {
  display: flex;
  height: 20px;
  font-size: 15px;
  color: red;
  flex-direction: row;
  justify-content: center;
}
.input-box {
  font-size: 18px;
  font-family: Arial, sans-serif;
  width: 690px;
  height: 180px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 10px;
  resize: none;
  box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: border-color 0.3s;
}

.input-box:focus {
  border-color: #248eff;

  outline: none;
}

.editor_button_ {
  background-color: #248eff;

  color: white;
  border: none;
  padding: 6px 15px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 16px;
  margin: 3px;
  margin-right: 15px;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.3s, transform 0.2s;
}
.editor_button_:hover {
  background-color: #419dff;
}

.editor_button_:active {
  transform: scale(0.95);
  background-color: #1787ff;
}
.editor_button {
  flex-direction: row;
  align-items: center;
  display: flex;
  justify-content: flex-start;
}
.editor {
  display: flex;
  flex-direction: column;
}
.suggestion-item {
  padding: 10px;
  cursor: pointer;
}
.suggestion-item:hover {
  background: rgba(255, 255, 255, 0.3);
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
.author {
  display: inline-block;
  color: rgb(0, 0, 255);
  text-decoration: none;
  cursor: pointer;
}

.author:hover {
  color: rgb(0, 0, 139);
}
.tabs {
  display: flex;
  position: relative;
  border-bottom: 2px solid #ccc;
}

.tab {
  padding: 10px 20px;
  cursor: pointer;
  transition: color 0.3s;
}
#tab_me {
  padding-left: 30px;
  padding-right: 30px;
}
.tab:hover {
  color: #007bff;
}

.active {
  font-weight: bold;
  color: #007bff;
}

.indicator {
  position: absolute;
  bottom: 0;
  height: 2px;
  background: #007bff;
  width: 85px;
  transition: transform 0.3s ease;
}

.content {
  padding: 20px;
}
.posts_top {
  display: flex;
  flex-direction: column;
}
#investigation_svg {
  position: absolute;
  left: -10px;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 20px;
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
  width: 100%;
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
  margin-right: 40px;
  justify-content: center;
  flex-direction: row;
}
#login,
#register {
  margin-right: 20px;
  margin-left: 20px;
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
    