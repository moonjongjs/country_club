<template>
        <section id="section2">
            <a href="#">
                <div class="banner-box">
                    <div class="left">
                        <img src="../../../images/배너/배너.jpg" alt="">
                    </div>
                    <div class="center">
                        <div class="text-box">
                            <h2>Lorem ipsum, dolor sit amet consectetur adipisicing elit.</h2>
                            <p>
                                Lorem ipsum, dolor sit amet consectetur adipisicing elit. Quis ut fuga exercitationem debitis, minima eveniet saepe necessitatibus culpa delectus qui officia explicabo ullam molestiae consectetur. Esse possimus corporis quam nisi.
                                Quis, eveniet reiciendis! Optio quibusdam quasi voluptatum tempore asperiores! Aliquam impedit eius sit. Officia nisi cum suscipit quidem expedita quam dolorum placeat veritatis quis eligendi nobis, magni, laboriosam, non libero!
                            </p>    
                        </div>
                    </div>
                    <div class="right">
                       <span class="right-arrow"></span>
                    </div>                
                </div>
            </a>
        </section>
</template>

<script>
export default {
    name:'Section2Component'
}
</script>

<style lang="scss" scoped>
#wrap #main #section2 {
  width: 100%;
  height: 200px;
  background: #fff;
  padding: 10px;

  .banner-box {
    width: 100%;
    height: 100%;
    background: #fff;
    border: 1px solid #ddd;
    display: flex;
    transition: all 0.3s;
  }

  a:hover .banner-box {
    opacity: 0.7;
  }

  .banner-box {
    .left {
      width: 180px;
      height: 100%;
      padding: 20px;

      img {
        width: 100%;
        height: 100%;
      }
    }

    .center {
      width: calc(100% - 180px - 180px);
      height: 100%;
      padding: 0 40px;
      display: flex;
      align-items: center;

      .text-box {
        width: 100%;

        h2 {
          font-size: 24px;
          padding-bottom: 15px;
          color: var(--main-color);
          font-weight: 500;
        }

        p {
          font-size: 16px;
          line-height: 130%;
        }
      }
    }

    .right {
      width: 180px;
      height: 100%;
      display: flex;

      span.right-arrow {
        display: block;
        width: 60px;
        height: 60px;
        border: 8px solid var(--main-color);
        margin: auto;
        transform: rotate(45deg);
        border-left: 0;
        border-bottom: 0;
      }
    }
  }
}

/* 배너 박스 */

</style>