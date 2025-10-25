<script setup> 
import { reactive, ref, computed } from 'vue' 

const form = reactive({ 
name: '', 
email: '', 
age: null,        
role: 'student', 
interests: [],      
  password: '', 
  password2: '', 
  comment: '', 
  agree: false 
}) 

const touched = reactive({ 
  name: false, 
  email: false, 
  age: false, 
  role: false, 
  interests: false, 
  password: false, 
  password2: false, 
  comment: false, 
  agree: false 
}) 

const reEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/  
const isEmailValid = computed(() => reEmail.test(form.email)) 
const isAgeValid = computed(() => typeof form.age === 'number' && form.age >= 16) 
const isPasswordStrong = computed(() => form.password.trim().length >= 8) 
const isPasswordsMatch = computed(() => form.password === form.password2) 
const hasInterests = computed(() => form.interests.length > 0) 
const isAgree = computed(() => form.agree === true) 

const errors = computed(() => { 
  return { 
    name: form.name.trim() ? '' : 'Укажите имя', 
    email: form.email.trim() ? (isEmailValid.value ? '' : 'Неверный формат email') : 'Укажите email', 
    age: form.age === null || form.age === '' ? 'Укажите возраст' : (isAgeValid.value ? '' : 
'Возраст должен быть 16+'), 
    role: form.role ? '' : 'Выберите роль', 
    interests: hasInterests.value ? '' : 'Выберите хотя бы один интерес', 
    password: isPasswordStrong.value ? '' : 'Пароль — минимум 8 символов', 
    password2: isPasswordsMatch.value ? '' : 'Пароли не совпадают', 
    comment: form.comment.trim().length >= 0 ? '' : '',
    agree: isAgree.value ? '' : 'Необходимо согласие' 
  } 
}) 
 
const isValid = computed(() => Object.values(errors.value).every(e => e === '')) 

function onBlur(field) { 
  touched[field] = true 
} 
 
function inputClass(field) { 
  if (!touched[field]) return '' 
  return errors.value[field] ? 'is-invalid' : 'is-valid' 
} 
 
function onSubmit(e) { 
  e.preventDefault() 
  Object.keys(touched).forEach(k => touched[k] = true) 
  if (!isValid.value) return 
  alert('Форма валидна! Данные готовы к отправке в API.') 
} 
</script> 
 
<template> 
  <form @submit="onSubmit" novalidate class="form"> 
    <label>Имя</label> 
    <input 
      type="text" 
      v-model.trim="form.name" 
      @blur="onBlur('name')" 
      :class="inputClass('name')" 
      required 
      minlength="2" 
      placeholder="Иван" 
    /> 
    <p v-if="touched.name && errors.name" class="error">{{ errors.name }}</p> 

    <label>Email</label> 
    <input 
      type="email" 
      v-model.trim="form.email" 
      @blur="onBlur('email')" 
      :class="inputClass('email')" 
      required 
      placeholder="user@example.com" 
    /> 
    <p v-if="touched.email && errors.email" class="error">{{ errors.email }}</p> 

    <label>Возраст</label> 
    <input 
      type="number" 
      v-model.number="form.age" 
      @blur="onBlur('age')" 
      :class="inputClass('age')" 
      required 
      min="0" 
      placeholder="например, 18" 
    /> 
    <small>Тип данных: {{ typeof form.age }}</small> 
    <p v-if="touched.age && errors.age" class="error">{{ errors.age }}</p> 

    <label>Роль</label> 
    <select 
      v-model="form.role" 
      @blur="onBlur('role')" 
      :class="inputClass('role')" 
      required 
    > 
      <option value="student">Студент</option> 
      <option value="mentor">Наставник</option> 
      <option value="employer">Работодатель</option> 
    </select> 
    <p v-if="touched.role && errors.role" class="error">{{ errors.role }}</p> 

    <fieldset @blur.capture="onBlur('interests')" :class="inputClass('interests')"> 
      <legend>Интересы (выберите минимум один)</legend> 
      <label><input type="checkbox" value="frontend" v-model="form.interests" /> Frontend</label> 
      <label><input type="checkbox" value="backend"  v-model="form.interests" /> Backend</label> 
      <label><input type="checkbox" value="devops"   v-model="form.interests" /> DevOps</label> 
    </fieldset> 
    <p v-if="touched.interests && errors.interests" class="error">{{ errors.interests }}</p> 

    <label>Пароль</label> 
    <input 
      type="password" 
      v-model.lazy="form.password" 
      @blur="onBlur('password')" 
      :class="inputClass('password')" 
      required 
      minlength="8" 
      placeholder="минимум 8 символов" 
    /> 
    <p v-if="touched.password && errors.password" class="error">{{ errors.password }}</p> 

    <label>Подтверждение пароля</label> 
    <input 
      type="password" 
      v-model.lazy="form.password2" 
      @blur="onBlur('password2')" 
      :class="inputClass('password2')" 
      required 
      minlength="8" 
      placeholder="повторите пароль" 
    /> 
    <p v-if="touched.password2 && errors.password2" class="error">{{ errors.password2 }}</p> 

    <label>Комментарий (опционально)</label> 
    <textarea 
      v-model.trim="form.comment" 
      @blur="onBlur('comment')" 
      :class="inputClass('comment')" 
      rows="3" 
      placeholder="Короткое сообщение" 
    /> 

    <label class="agree"> 
      <input type="checkbox" v-model="form.agree" @blur="onBlur('agree')" /> 
      Я согласен с правилами 
    </label> 
    <p v-if="touched.agree && errors.agree" class="error">{{ errors.agree }}</p> 

    <button type="submit">Отправить</button> 

    <pre class="debug">{{ form }}</pre> 
  </form> 
</template> 
 
<style scoped> 
.form { max-width: 520px; display: grid; gap: .5rem; } 
input, select, textarea { padding: .5rem; border: 1px solid #cbd5e1; border-radius: .5rem; } 
.is-invalid { border-color: #ef4444; outline-color: #ef4444; } 
.is-valid { border-color: #22c55e; outline-color: #22c55e; } 
.error { color: #b91c1c; font-size: .9rem; } 
.agree { display: flex; gap: .5rem; align-items: center; } 
.debug { background: #0f172a; color: #e2e8f0; padding: .5rem; border-radius: .5rem; } 
</style>