<template>
    <div class="container">
        <Nav />
        <Main />
        <Statti :data="statti" />
        <Footer />
    </div>
</template>

<script>
import Nav from './components/Nav.vue';
import Main from './components/Main.vue';
import Statti from './components/Statti.vue';
import Footer from './components/Footer.vue';
import { computed } from 'vue';

export default {
    components: {Nav, Main, Statti, Footer},
};
</script>

<style lang="scss">
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

::selection {
    background: #e4e1e1;
}

.container {
    @media(min-width:1500px) {
        width: 1300px;
        margin: 0 auto;
    }
    @media(max-width:1500px) and (min-width: 900px) {
        width: 90%;
        margin: 10px 5%;
    }
}

* {
    margin: 0;
    padding: 0;
}

body {
    background: #e7e2e2 !important;
    font-family: "Poppins", sans-serif;
}

</style>