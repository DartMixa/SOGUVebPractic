<template>
  <div v-if="user === ''">
    <h3>Войдите</h3>
    <input v-model="regUserName" placeholder="Введите своё имя">
    <button @click="reg()">Войти</button>
  </div>
  <h3 v-else>Пользователь: {{user}}</h3>
  
  <div>
    <h3>добовить пост</h3>

    <textarea v-model="newPostText" placeholder="введите текст поста"/>
    <button @click="post()">Опубликовать</button>
  </div>

  <div>
    <h1>Лента</h1>
    <div v-for="post in posts":kew = "post.id">
      <h4>{{post.author}}</h4>
      <p>{{post.date}}</p>
      <p>{{post.text}}</p>
      <button @click="like(post.id)">{{post.liked ? "❤" : "🤍"}}{{post.likes}}</button>
      <button v-if="user == post.author" @click="delPost(post.id)">Удалитиь пост</button>
    </div>

  </div>
</template>

<script setup>
  import {ref, computed} from 'vue'
  const posts = ref(
  [
  {
    id: 1,
    author: "Ирина",
    text: "Сегодня утром поняла, что кофе — это не просто напиток, а целый ритуал. Пока варится турка, успеваю помечтать у окна и построить планы на день. А вы замечали, как вкус кофе меняется в зависимости от настроения? Добавьте в жизнь немного уюта, даже если за окном серо.",
    date: "2024-02-15",
    likes: 45,
    liked: false
  },
  {
    id: 2,
    author: "Сергей",
    text: "Закончил читать книгу, которая полностью перевернула моё представление о времени. Оказывается, мы сами решаем, куда его тратить и на что наполнять свои дни. Очень советую иногда останавливаться и задавать себе вопрос: 'А туда ли я иду?'. Осознанность — ключ к счастью.",
    date: "2024-02-16",
    likes: 78,
    liked: false
  },
  {
    id: 3,
    author: "Анна",
    text: "Вчера случайно встретила школьную подругу, которую не видела лет десять. Мы проговорили три часа, как будто и не расставались. Это было так тепло и душевно, что я до сих пор под впечатлением. Цените старые связи, они греют лучше любого пледа.",
    date: "2024-02-14",
    likes: 102,
    liked: false
  },
  {
    id: 4,
    author: "Дмитрий",
    text: "Наконец-то выбрался в поход в горы на выходные. Тишина, снег и невероятный воздух — лучшее лекарство от городской суеты. Когда стоишь на вершине и смотришь вниз, все проблемы кажутся такими маленькими. Рекомендую каждому иногда менять бетонные джунгли на настоящие.",
    date: "2024-02-12",
    likes: 156,
    liked: false
  },
  {
    id: 5,
    author: "Елена",
    text: "Решила научиться печь настоящий французский багет. С третьей попытки у меня получилась хрустящая корочка! Это магия — превращать муку, воду и дрожжи в нечто волшебное. Теперь буду радовать домашних по выходным ароматной выпечкой.",
    date: "2024-02-17",
    likes: 34,
    liked: false
  }
])
  const users = ref(
[
"Ирина",
"Сергей",
"Анна",
"Дмитрий",
"Елена",
])
  const newPostText = ref("")
  const user = ref('')

  const regUserName = ref("")

  function reg()
  {
    if(regUserName.value !== "")
    {
      if(users.value.includes(regUserName.value))
      {
        user.value = regUserName.value
      }
      else
      {
        users.value.push(regUserName.value)
        user.value = regUserName.value
      }
    }
  }
  function post()
  {
    if (user.value !== "" && newPostText.value != ""){
    const today = new Date();
    const year = today.getFullYear();
    const month = String(today.getMonth() + 1).padStart(2, '0');
    const day = String(today.getDate()).padStart(2, '0');
    const formattedDate = `${year}-${month}-${day}`;
    posts.value.push({
    id: Math.random(),
    author: user.value,
    text: newPostText.value,
    date: formattedDate,
    likes: 0,
    liked: false
  },)
  newPostText.value=""}
  }
  function like(postId)
  {
    if (user.value !== "")
    {
      let post = posts.value.filter(x => x.id === postId)[0];
      post.liked = !post.liked
      if (post.liked) post.likes += 1
      else post.likes -= 1
    }
  }

  function delPost(postId)
  {
    let post = posts.value.filter(x => x.id === postId)[0];
    posts.value.splice(posts.value.indexOf(post), 1)
  }

</script>
























