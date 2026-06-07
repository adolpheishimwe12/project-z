<template>
  <div class="container">
    <div class="card">

      <!-- LOGIN -->
      <div v-if="isLogin">
        <h1>Login</h1>

        <form @submit.prevent="login">
          <div class="input-group">
            <label>Email</label>
            <input
              type="email"
              v-model="email"
              placeholder="Enter your email"
              required
            />
          </div>

          <div class="input-group">
            <label>Password</label>

            <div class="password-box">
              <input
                :type="showPassword ? 'text' : 'password'"
                v-model="password"
                placeholder="Enter your password"
                required
              />

              <button
                type="button"
                class="show-btn"
                @click="showPassword = !showPassword"
              >
                {{ showPassword ? "Hide" : "Show" }}
              </button>
            </div>
          </div>

          <button class="submit-btn" type="submit">
            Login
          </button>
        </form>

        <p class="switch-text">
          Don't have an account?
          <a href="#" @click.prevent="switchForm(false)">
            Sign Up
          </a>
        </p>
      </div>

      <!-- SIGN UP -->
      <div v-else>
        <h1>Create Account</h1>

        <form @submit.prevent="signup">
          <div class="input-group">
            <label>Username</label>
            <input
              type="text"
              v-model="username"
              placeholder="Enter username"
              required
            />
          </div>

          <div class="input-group">
            <label>Email</label>
            <input
              type="email"
              v-model="email"
              placeholder="Enter email"
              required
            />
          </div>

          <div class="input-group">
            <label>Password</label>

            <div class="password-box">
              <input
                :type="showPassword ? 'text' : 'password'"
                v-model="password"
                placeholder="Create password"
                required
              />

              <button
                type="button"
                class="show-btn"
                @click="showPassword = !showPassword"
              >
                {{ showPassword ? "Hide" : "Show" }}
              </button>
            </div>
          </div>

          <div class="input-group">
            <label>Confirm Password</label>
            <input
              :type="showPassword ? 'text' : 'password'"
              v-model="confirmPassword"
              placeholder="Confirm password"
              required
            />
          </div>

          <button class="submit-btn" type="submit">
            Sign Up
          </button>
        </form>

        <p class="switch-text">
          Already have an account?
          <a href="#" @click.prevent="switchForm(true)">
            Login
          </a>
        </p>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isLogin = ref(true);

const username = ref("");
const email = ref("");
const password = ref("");
const confirmPassword = ref("");

const showPassword = ref(false);

function switchForm(value) {
  isLogin.value = value;

  email.value = "";
  password.value = "";
  confirmPassword.value = "";
}

function login() {
  alert(`Welcome back ${email.value}`);
}

function signup() {
  if (password.value !== confirmPassword.value) {
    alert("Passwords do not match!");
    return;
  }

  alert(`Account created successfully for ${username.value}`);

  switchForm(true);
}
</script>

<style scoped>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

.container{
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(135deg,#42b883,#35495e);
  font-family:Arial,sans-serif;
}

.card{
  width:400px;
  background:white;
  padding:35px;
  border-radius:20px;
  box-shadow:0 10px 30px rgba(0,0,0,.2);
}

h1{
  text-align:center;
  color:#42b883;
  margin-bottom:25px;
}

.input-group{
  margin-bottom:18px;
}

label{
  display:block;
  margin-bottom:8px;
  font-weight:bold;
}

input{
  width:100%;
  padding:14px;
  border:1px solid #ddd;
  border-radius:10px;
  outline:none;
}

input:focus{
  border-color:#42b883;
}

.password-box{
  display:flex;
  gap:10px;
}

.show-btn{
  background:#42b883;
  color:white;
  border:none;
  padding:0 15px;
  border-radius:10px;
  cursor:pointer;
}

.submit-btn{
  width:100%;
  padding:15px;
  border:none;
  background:#42b883;
  color:white;
  border-radius:10px;
  font-size:16px;
  cursor:pointer;
}

.submit-btn:hover,
.show-btn:hover{
  background:#36996f;
}

.switch-text{
  text-align:center;
  margin-top:20px;
}

.switch-text a{
  color:#42b883;
  text-decoration:none;
  font-weight:bold;
}

@media(max-width:500px){
  .card{
    width:90%;
  }

  .password-box{
    flex-direction:column;
  }

  .show-btn{
    padding:14px;
  }
}
</style>