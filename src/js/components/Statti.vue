<template>
    <div class="article-card my-5">
        <div class="d-flex justify-content-between mb-4">
            <h1>Новини</h1>
        </div>
        <div class="row">
            <div class="col-md-8">
                <div class="row g-4">
                    <div class="col-md-6" v-for="article in visiblestattis" :key="article.title">
                        <div class="card h-100 shadow-sm">
                            <img :src="article.foto" class="card-img-top" alt="">
                            <div class="card-body">
                                <h5 class="card-title">{{ article.title }}</h5>
                                <p class="card-text">{{ article.intro }}</p>
                            </div>
                        </div>
                    </div>

                </div>
                <div class="text-center mt-4">
                    <button v-if="shownCount < 12" class="btn btn-danger btn1" @click="showMore">Показати більше</button>
                </div>
            </div>
            
            <div class="col-md-4">
                <div class="card mb-4">
                    <div class="card-body">
                        <h1 class="left">Анонси</h1>
                        <p>
                            Elitam sem malesuada magna milis euismod.
                            Cras mattis consectetur purus sit amet fermentim.
                            Aenean lacinia bibendum nulla sed consectir.
                        </p>
                    </div>
                </div>
                <div class="card mb-4 bg-primary text-light">
                    <img src="img/imgveb.jpg" class="card-img-top">
                    <div class="card-body">
                        <h3>Порівняння двіжков: Unreal Engine 4 проти Unity 5</h3>
                        <p>
                            Вибрати двіжок діло не просте, особливо коли двоє дуже хороші.
                            В статті ми проведемо зрівняння двох програм і вияснимо,
                            який двіжок використовувати саме Вам!
                        </p>
                        <button type="submit" class="btn btn-danger">Читати дальше</button>
                    </div>
                </div>
            </div>
        </div>
    </div> 
</template>

<script>
export default {
data () {
        return {
            statti: [
                 {
                    foto: "https://images.unsplash.com/photo-1518770660439-4636190af475",
                    title: "Нові тренди у веб-розробці 2025",
                    intro: "Розбираємо, які технології стануть основними у фронтенд та бекенд розробці цього року."
                },
                {
                    foto: "https://images.unsplash.com/photo-1555066931-4365d14bab8c",
                    title: "Чому Python все ще №1?",
                    intro: "Розглянемо основні причини, чому Python продовжує утримувати лідерські позиції у програмуванні."
                },
                {
                    foto: "https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7",
                    title: "Як працює штучний інтелект?",
                    intro: "Просте пояснення того, як AI обробляє дані, приймає рішення та навчається."
                },
                {
                    foto: "https://images.unsplash.com/photo-1537432376769-00a5df57c11b",
                    title: "Unity чи Unreal Engine — що вибрати?",
                    intro: "У цій статті порівнюємо можливості, продуктивність та екосистеми двох найпотужніших ігрових двіжків."
                },
                {
                    foto: "https://images.unsplash.com/photo-1556155092-8707de31f9c4",
                    title: "JavaScript: що нового у 2025 році?",
                    intro: "Огляд найсвіжіших оновлень мови, нових фіч і майбутніх стандартів."
                },
                {
                    foto: "https://images.unsplash.com/photo-1504384308090-c894fdcc538d",
                    title: "Чи варто вчитись Go у 2025?",
                    intro: "Go стає дедалі популярнішим. Дізнайся, у яких сферах він найкраще підходить."
                },
                {
                    foto: "https://images.unsplash.com/photo-1542831371-29b0f74f9713",
                    title: "DevOps: повний старт для новачків",
                    intro: "Що таке DevOps, які інструменти потрібні та як почати карʼєру у цій сфері."
                },
                {
                    foto: "https://images.unsplash.com/photo-1498050108023-c5249f4df085",
                    title: "React чи Vue — український вибір",
                    intro: "Порівнюємо два найпопулярніші фреймворки та визначаємо, який кращий у 2025."
                },
                {
                    foto: "https://images.unsplash.com/photo-1518770660439-4636190af475",
                    title: "AI та кібербезпека",
                    intro: "Як штучний інтелект допомагає знаходити вразливості та захищати системи."
                },
                {
                    foto: "https://images.unsplash.com/photo-1547658718-b0b06d1b3e44",
                    title: "Нові можливості HTML6",
                    intro: "Хоч HTML6 лише формується, розглядаємо, які зміни очікуються."
                },
                {
                    foto: "https://images.unsplash.com/photo-1518779578993-ec3579fee39f",
                    title: "Cloud Computing: майбутнє тут",
                    intro: "Хмарні технології входять у нову епоху — ось що важливо знати."
                },
                {
                    foto: "https://images.unsplash.com/photo-1555949963-aa79dcee981d",
                    title: "5 порад для швидкого росту junior-розробника",
                    intro: "Як прокачати навички, портфоліо та підготуватися до першої роботи."
                }
            ],
            shownCount: 4
        };
    },
    computed: {
        visiblestattis() {
            return this.statti.slice(0, this.shownCount);
        }
    },
    methods: {
        showMore() {
            this.shownCount+=4;
        }
    }
}
</script>

<style lang="scss" scoped>


.article-card {

    .card-body {
        position: relative;
    }

    .left {
            position: absolute;
            bottom: 110%;
        }

    p {
        font-size: 20px;
    }

    img {
        width: 100%;
        height: 200px;
    }

    .btn1 {
        margin-bottom: 150px;
    }
}

</style>