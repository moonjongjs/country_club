<template>
    <footer id="footer">
        <div class="left">
            <h1>
                <a href="#" title="조이컨트리클럽 홈">
                    <img src="../../images/로고/로고.jpg" alt="조이컨트리클럽 로고 이미지">
                </a>
            </h1>
        </div>
        <div class="center">
            <div class="center-box">
                <p>사업자등록번호 : 201-81-21515 주식회사 에스씨케이컴퍼니 대표이사 : 손정현 TEL : 1522-3232 개인정보 보호책임자 : 이찬우</p>
                <p>ⓒ 2025 Starbucks Coffee Company. All Rights Reserved.</p>
            </div>
        </div>
        <div class="right">
            <a href="#" title="페이스북"><img src="../../images/푸터/sns1.jpg" alt=""></a>
            <a href="#" title="트위터"><img src="../../images/푸터/sns2.jpg" alt=""></a>
            <a href="#" title="인스타그램"><img src="../../images/푸터/sns3.jpg" alt=""></a>
        </div>
    </footer> 
</template>

<script>
export default {
    name:'FooterComponent'
}
</script>

<style lang="scss" scoped>
#wrap #footer {
  width: 100%;
  height: 100px;
  background: #f0f0f0;
  position: absolute;
  bottom: 0;
  left: 0;
  z-index: 2;
  display: flex;

  .left {
    width: 200px;
    height: 100px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--main-color);

    h1 {
      width: 100%;

      a {
        display: block;
        width: 100%;

        img {
          width: 100%;
          filter: grayscale(1);
        }
      }
    }
  }

  .center {
    width: calc(100% - 200px - 200px);
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;

    div {
      width: 100%;

      p {
        width: 100%;
        padding: 3px 0;
        color: #777;
      }
    }
  }

  .right {
    width: 200px;
    display: flex;
    align-items: center;
    justify-content: center;

    a {
      margin: 0 7px;

      img {
        width: 30px;
        transition: opacity 0.3s;
      }

      &:hover img {
        opacity: 0.7;
      }
    }
  }
}

</style>