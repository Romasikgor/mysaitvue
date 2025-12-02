<template>
    <div class="main-holder">
		<div class="img-holder">
			<img class="logo" src="img/27183.jpg" alt="logo">
			<h3>itProger<br><span>Blog</span></h3>
		</div>
		<div class="input-container">
			<input @click="openPoshyk=true" type="text" placeholder="Пошук">
		</div>
		<div class="nav">
			<ul class="nav__pk">
				<li><a href="#">Головна</a></li>
				<li><a href="#">Статьї</a></li>
				<li><a href="#">Контакти</a></li>
			</ul>
		</div>
	</div>

    <div class="input__open" v-if="openPoshyk">
        <div>
            <h1>Форма пошуку</h1>
            <div class="input__icon"> 
                <input type="text" placeholder="Пошук"></input>
                <i class="fa-solid fa-magnifying-glass" @click="icon()"></i>
            </div>
        </div>
        <button @click="openPoshyk=false">Закрити</button>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                openPoshyk: false,
            }
        },
        methods: {
            icon() {
                location.reload();
            },
        }
    }
</script>

<style lang="scss" scoped>

.main-holder {
    width: 100%;
    padding: 20px;
    margin: 30px 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #fff;
    border-radius: 8px;
    box-shadow: 0px 3px 0px rgba(153, 144, 144, 0.5);

    @media (max-width: 1055px) {
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
    }

    .img-holder {
        display: flex;
        justify-content: space-between;
        align-items: center;

        .logo {
            width: 90px;
            height: 90pxscreen;
            background: #fff;
            transition: transform 600ms ease;
            margin-right: 15px;

            &:hover {
                cursor: pointer;
                transform: rotate(360deg);
            }
        }

        h3 {
            font-size: 26px;
            font-weight: 800;

            span {
                color: rgb(185, 22, 22);
            }
        }
    }

    .input-container {
        width: 100%;
        display: flex;
        justify-content: center;
        margin: 20px 0;

        input {
            width: 70%;
            margin: 0 auto;
            font-size: 16px;
            padding: 10px;
            border: 1px solid silver;
            border-radius: 4px;
            outline: none;

            @media (max-width:1055px) {
                width: 100%;
            }

            &:focus {
                background: #ccc;
            }
        }
    }

    .nav__pk {
        display: flex;
        list-style: none;

        @media (max-width:1055px) {
           padding-left: 0px;
        }

        a {
            text-decoration: none;
            color: #000;
            font-size: 20px;
            margin-right: 5px;
            border: 1px solid silver;
            background: #f5f6f6;
            padding: 10px;
            border-radius: 5px;

            @media (max-width:360px) {
                font-size: 15px;
            }

            &:hover {
                background-color: red;
                color:  #f5f6f6;
                font-weight: 600;
            }
        }
    }
}

.input__open {
    position: fixed;
    top: 0;
    left: 0;
    padding-top: 10%;
    padding-left: 20%;
    background: rgba(223, 223, 223, 0.9);
    width: 100%;
    height: 100vh;
    z-index: 9999;
    
    @media (max-width:390px) {
        margin: 0 auto;
    }

    h1 {
        font-size: 35px;
        color: rgb(185, 22, 22);
        margin-bottom: 40px;
    }

    .input__icon {
        position: relative;
        width: 80%;
        max-width: 1000px;
        margin-bottom: 30px;

        input {
        width: 100%;
        margin-bottom: 10px;
        background: #fff;
        color: #000;
        font-size: 16px;
        padding: 10px 40px 10px 10px;
        border: 1px solid #ccc;
        border-radius: 5px;

            &:focus {
                outline: none;
                border: 2px solid rgb(88, 88, 247);
            }
        }
    }

    i {
        position: absolute;
        right: 10px;
        top: 38%;
        transform: translateY(-50%);
        cursor: pointer;
    }

    button {
        background:rgb(185, 22, 22);
        color: #fff;
        border: none;
        border-radius: 5px;
        padding: 5px 15px;
        cursor: pointer;

        &:hover {
            background: rgb(143, 57, 57);
            color: #ccc;
        }

        &:active {
            background: #fff;
            color: rgb(185, 22, 22);
        }
    }

}
</style>