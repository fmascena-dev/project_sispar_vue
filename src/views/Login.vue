<template>
    <img src="./login.png" alt="imagem de navio cargueiro" />

    <div>
      <img src="./logo_sispar.svg" alt="">
      <h1>Boas vindas ao Novo Portal Sispar</h1>
      <p>Sistema de Emissão de Boletos e Parcelamento</p>

      <form action="">
        <input type="email" name="Email" id="">
        <input type="password" name="Senha" id="">
        <a href="">Esqueci minha senha</a>

        <div>
          <button>Entrar</button>
          <button>Criar conta</button>
        </div>
      </form>
    </div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'LoginPage',
})
</script>

<style></style>
