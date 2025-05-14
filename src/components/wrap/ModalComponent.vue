<template>
    <div class="modal">
        <div class="container">  

            <ul>
                <li>
                    <h1>Explicabo adipisci, nam possimus aut earum saepe!</h1>
                </li>
                <li>
                    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatum amet omnis molestiae natus iste architecto doloribus ex voluptatem, minus dignissimos praesentium, laudantium facere? In quam nemo excepturi nobis, ut maxime.</p>
                    <p>Aut quia dolorum nemo assumenda asperiores blanditiis hic voluptatibus architecto error, nihil molestias tenetur earum, dolor quas, provident quo laborum. Beatae earum rem eos, illo nesciunt vero esse autem voluptatem.</p>
                </li>
            </ul>
            
            <button class="close-btn">닫기</button>
        </div>
    </div>
</template>

<script>
export default {
    name:'ModalComponent'
}    
</script>

<style lang="scss" scoped>

#wrap .modal {
  z-index: 4;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background: rgba(0, 0, 0, 0.3);
  display: flex;
  display: none;

  &.on {
    display: flex;
  }

  .container {
    width: 700px;
    background: #fff;
    padding-bottom: 80px;
    position: relative;
    margin: auto;

    ul {
      padding: 20px;

      li {
        width: 100%;
        border-bottom: 1px solid #ccc;

        &:nth-child(1) {
          height: 70px;
          display: flex;
          align-items: center;
          border-top: 2px solid #000;
        }

        &:nth-child(2) {
          padding: 10px 0;
        }

        h1 {
          font-size: 23px;
          color: #111;
        }

        p {
          padding: 10px 0;
          line-height: 170%;
        }
      }
    }

    button {
      position: absolute;
      right: 20px;
      bottom: 20px;
      width: 100px;
      height: 40px;
      background: var(--main-color);
      color: #fff;
      font-weight: 500;
      font-size: 16px;
      border: 0;
      cursor: pointer;
    }
  }
}

</style>