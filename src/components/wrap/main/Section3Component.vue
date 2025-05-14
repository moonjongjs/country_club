<template>
  <section id="section3">
    <section id="section3">
            <div class="container">
                <button class="notice-btn">공지사항</button>
                <button class="gallery-btn">갤러리</button>
                <div class="box notice-box">                    
                    <ul>
                        <li><a href="#" class="modal-open">Lorem ipsum dolor sit amet consectetur, adipisicing elit. Id, perspiciatis tempore ducimus qui repudiandae commodi officiis laborum tempora a rem provident similique! Numquam repellendus quidem optio rem repellat, maiores consequuntur?</a><span>2025-04-25</span></li>
                        <li><a href="#">Deleniti dolor repudiandae quibusdam cumque facilis excepturi quisquam expedita quidem, necessitatibus mollitia, similique aperiam eaque, reiciendis dolore quas illum illo sunt sint. Repellat laborum tempore nisi! Debitis unde nulla id.</a><span>2025-04-22</span></li>
                        <li><a href="#">Soluta facilis sapiente dolore praesentium consequuntur ipsa reiciendis nihil culpa quas veritatis ea cumque ad eligendi earum inventore, aperiam unde quo eos iste perspiciatis modi! Sed iusto assumenda eveniet dolorum?</a><span>2025-04-20</span></li>
                        <li><a href="#">Accusamus, nisi aperiam sunt quasi maxime eius dolorum at error iusto consectetur atque natus debitis quia veniam! Animi numquam inventore nesciunt minima error culpa! Voluptatum ut ullam vel ex dolorum?</a><span>2025-04-17</span></li>
                    </ul>
                </div>
                <div class="box gallery-box">
                    <ul>
                        <li>
                            <a href="#" title="갤러리1"><img src="../../../images/갤러리/갤러리1.jpg" alt=""></a>
                        </li>
                        <li>
                            <a href="#" title="갤러리2"><img src="../../../images/갤러리/갤러리2.jpg" alt=""></a>
                        </li>    
                        <li>
                            <a href="#" title="갤러리3"><img src="../../../images/갤러리/갤러리3.jpg" alt=""></a>
                        </li>
                    </ul>
                </div>
            </div>
        </section>
  </section>
</template>

<script>
export default {
    name: 'Section3Component'
}
</script>

<style lang="scss" scoped>
#wrap #main #section3 {
  width: 100%;
  height: 250px;
  background: #fff;
  padding: 10px;
  border-top: 1px solid #eee;

  .container {
    width: 100%;
    height: 100%;
    position: relative;
    padding-top: 34px;

    button {
      width: 100px;
      height: 35px;
      border: 1px solid #ccc;
      border-bottom: 0;
      border-radius: 5px 5px 0 0;
      position: absolute;
      top: 0;

      &.notice-btn {
        background: #fff;
        left: 10px;
        z-index: 3;
        color: var(--main-color);
        cursor: default;

        &.on {
          z-index: 1;
          background: var(--sub-color);
          color: #fff;
          cursor: pointer;
        }
      }

      &.gallery-btn {
        background: var(--sub-color);
        cursor: pointer;
        left: 110px;
        z-index: 1;
        color: #fff;

        &.on {
          background: #fff;
          z-index: 3;
          color: var(--main-color);
          cursor: default;
        }
      }
    }

    .box {
      border: 1px solid #ccc;
      background: #fff;
      width: 100%;
      height: 100%;
      position: relative;
      z-index: 2;
      padding: 0 20px;
      display: flex;
      align-items: center;

      &.notice-box {
        display: flex;

        &.on {
          display: none;
        }

        ul {
          width: 100%;

          li {
            width: 100%;
            padding: 10px 0;
            display: flex;
            position: relative;
            padding-left: 10px;

            &::after {
              content: '';
              position: absolute;
              left: 0;
              top: 50%;
              width: 3px;
              height: 3px;
              margin-top: -1.5px;
              background: #000;
            }

            a {
              width: calc(100% - 200px);
              white-space: nowrap;
              overflow: hidden;
              text-overflow: ellipsis;
              transition: color 0.3s;

              &:hover {
                color: var(--sub-color);
              }
            }

            span {
              width: 200px;
              text-align: right;
              color: #999;
            }
          }
        }
      }

      &.gallery-box {
        display: none;
        padding: 0;

        &.on {
          display: flex;
        }

        ul {
          width: 100%;
          display: flex;

          li {
            width: calc(100% / 3);

            a {
              display: block;
              width: calc(100% - 10px);
              margin: 0 10px;
              overflow: hidden;

              img {
                width: 100%;
                height: 100%;
                object-fit: cover;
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
  }
}

</style>