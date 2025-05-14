<template>
  <section id="section1">
      <!-- 메인슬라이드 -->
      <div class="slide-container">
          <div class="slide-view">
              <ul class="slide-wrap">
                  <li class="slide slide3">
                      <a href="#" title="[충북]★대호단양 ★ 1박2일 골프패키지">
                          <img src="../../../images/슬라이드/슬라이드3.jpg" alt="">
                          <h2>[충북]★대호단양 ★ 1박2일 골프패키지</h2>
                      </a>
                  </li>                        
                  <li class="slide slide1">
                      <a href="#" title="[강원] ★휘닉스파크★1박2일 골프패키지~!!">
                          <img src="../../../images/슬라이드/슬라이드1.jpg" alt="">
                          <h2>[강원] ★휘닉스파크★1박2일 골프패키지~!!</h2>
                      </a>
                  </li>
                  <li class="slide slide2">
                      <a href="#" title="[제주] 크라운컨트리클럽 1박2일 패키지">
                          <img src="../../../images/슬라이드/슬라이드2.jpg" alt="">
                          <h2>[제주] 크라운컨트리클럽 1박2일 패키지</h2>
                      </a>
                  </li>
                  <li class="slide slide3">
                      <a href="#" title="[충북]★대호단양 ★ 1박2일 골프패키지">
                          <img src="../../../images/슬라이드/슬라이드3.jpg" alt="">
                          <h2>[충북]★대호단양 ★ 1박2일 골프패키지</h2>
                      </a>
                  </li>
                  <li class="slide slide1">
                      <a href="#" title="[강원] ★휘닉스파크★1박2일 골프패키지~!!">
                          <img src="../../../images/슬라이드/슬라이드1.jpg" alt="">
                          <h2>[강원] ★휘닉스파크★1박2일 골프패키지~!!</h2>
                      </a>
                  </li>                        
              </ul>
          </div>
      </div>
      
      <!-- 바로가기 -->
      <div class="direct-box">
          <ul>
              <li>
                  <a href="#" title="바로가기1">
                      <img src="../../../images/바로가기/바로가기1.jpg" alt="">
                  </a>
              </li>
              <li>
                  <a href="#" title="바로가기2">
                      <img src="../../../images/바로가기/바로가기2.jpg" alt="">
                  </a>
              </li>
              <li>
                  <a href="#" title="바로가기3">
                      <img src="../../../images/바로가기/바로가기3.jpg" alt="">
                  </a>
              </li>
          </ul>
      </div>

  </section>
</template>

<script>
export default {
    name:'Section1Component'
}
</script>

<style lang="scss" scoped>
#wrap #main #section1 {
  width: 100%;
  height: 400px;
  background-color: #cc9;
  position: relative;

  /* 바로가기 조상 */

  .slide-container {
    width: 100%;
    height: 400px;
    position: relative;
    z-index: 1;

    /* 바로가기 밑면 위치 */

    .slide-view {
      width: 100%;
      height: 400px;
      overflow: hidden;

      .slide-wrap {
        width: 100%;
        height: calc(400px * 5);
        margin-top: -400px;
        position: relative;

        /* 반드시 필수 */
        top: calc(-400px * 0);

        /* 테스팅 */

        .slide {
          width: 100%;
          height: 400px;

          a {
            display: block;
            position: relative;
            width: 100%;
            height: 400px;

            img {
              position: relative;
              z-index: 1;
              width: 100%;
              height: 400px;
              object-fit: cover;
            }

            h2 {
              position: absolute;
              top: 50%;
              left: 0;
              width: 100%;
              height: 60px;
              margin-top: -30px;
              display: flex;
              justify-content: center;
              align-items: center;
              z-index: 2;
              font-size: 40px;
              font-weight: 600;
              color: rgba(255, 255, 255, 1);
            }
          }
        }
      }
    }
  }

  .direct-box {
    z-index: 2;
    position: absolute;
    top: 0;
    right: 0;
    width: 140px;

    /* border: 2px solid var(--sub-color); */
    background: #fff;

    ul {
      width: 100%;
      padding: 0 10px;

      li {
        width: 100%;

        &:nth-child(2) {
          border-top: 1px solid var(--sub-color);
          border-bottom: 1px solid var(--sub-color);
        }

        a {
          width: 100%;
          display: block;
          margin: 10px 0;

          img {
            width: 100%;
            transition: all 0.3s;
          }

          &:hover img {
            opacity: 0.7;
          }
        }
      }
    }
  }
}

/* 바로가기 */

</style>