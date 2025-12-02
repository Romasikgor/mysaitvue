<template>
    <div class="main">
        <div class="section-main">
		<div>
			<h1>3 основні сфери<br> використання мови<br> Python</h1>
			<p>До початку активного вивчення любої мови<br>програмування правильно треба би задуматися про сферу<br>
					його використання. Ми розповімо про 3 самих популярних<br> сферах використання мови Phyton</p>
			<button>Читати дальше</button>
			</div>
			<div class="article-main">
				<h3>mozilla <i class="fa-solid fa-heart"></i> RUST</h3>
			</div>
	</div>
    </div>
</template>

<script>

</script>

<style lang="scss" scoped>


.main {
    background: rgb(184, 21, 21);
    border: 2px solid #000;
    border-radius: 5px;
    height: 100%;

    .section-main {
        display: flex;
        justify-content: space-between;
        padding: 30px 20px;

        @media (max-width:1200px) {
            flex-direction: column;
            gap: 20px;
            text-align: center;
            align-items: center;
        }

        h1 {
            color: #fff;
            font-size: 55px;
            font-weight: 600;
            margin-bottom: 15px;

            @media (max-width:450px) {
                font-size: 30px;
            }
        }

        p {
            color: #fff;
            font-size: 25px;
            margin-bottom: 15px;
        }

        button {
            color: #fff;
            background: red;
            padding: 8px 10px;
            border: none;
            border-radius: 5px;
            font-size: 16px;

            &:hover {
                background: #fff;
                color: red;
            }
        }
    }

    .article-main {
        width: 50%;
        height: 30%;
        margin-left: 30px;
        color: #fff;
        background: red;
        border: 5px solid #ffff;
        border-radius: 5px;
        text-align: center;
        display: flex;
        justify-content: center;
        align-items: center;

        @media (max-width:1200px) and (min-width:770px) {
            width: 70%;
            height: 300px;
        }
        @media (max-width:770px) and (min-width:370px) {
            width: 90%;
            margin: 0 auto;
            height: 200px;  
        }
        @media (max-width: 370px) {
            width: 100%;
            margin: 0 auto;
            height: 100px;
        }

        h3 {
            font-size: 60px;
            line-height: 400px;

            @media (max-width: 770px) and (min-width:370px) {
                font-size: 35px;
            }
            @media (max-width: 370px) {
                font-size: 20px;
            }
        }
    }
}
</style>