<template>
    <header id="header">
       <ul>
        <li>            
            <h1>
                <a href="#" title="조이컨트리클럽 홈">
                    <img src="../../images/로고/로고.jpg" alt="조이컨트리클럽 로고 이미지">
                </a>
            </h1>
        </li>
        <li>
            <nav id="nav">
                <ul>
                    <li>
                        <a href="#" class="main-btn" title="CLUB">CLUB</a>
                        <div class="sub sub1">
                            <div class="sub-container">
                                <ul>
                                    <li><a href="#">클럽소개</a></li>
                                    <li><a href="#">클럽소개</a></li>
                                </ul>
                            </div>
                        </div>
                    </li>
                    <li>
                        <a href="#" class="main-btn" title="BOOKING">BOOKING</a>
                        <div class="sub sub2">
                            <div class="sub-container">
                                <ul>
                                    <li><a href="#">요금안내</a></li>
                                    <li><a href="#">예약안내</a></li>
                                    <li><a href="#">위약안내</a></li>
                                </ul>
                            </div>
                        </div>
                    </li>
                    <li>
                        <a href="#" class="main-btn" title="INFORMATION">INFORMATION</a>
                        <div class="sub sub3">
                            <div class="sub-container">
                                <ul>
                                    <li><a href="#">명예의 전당</a></li>
                                    <li><a href="#">이벤트</a></li>
                                    <li><a href="#">자료실</a></li>
                                    <li><a href="#">포토갤러리</a></li>
                                </ul>
                            </div>
                        </div>                    
                    </li>
                    <li>
                        <a href="#" class="main-btn" title="COMMUNITY">COMMUNITY</a>
                        <div class="sub sub4">
                            <div class="sub-container">
                                <ul>
                                    <li><a href="#">공지사항</a></li>
                                    <li><a href="#">Q&A</a></li>
                                </ul>
                            </div>
                        </div>                        
                    </li>
                </ul>
            </nav>
        </li>
        <li>
            <div class="spot-menu">
                <a href="#">스팟메뉴1 </a>
                <i>|</i>
                <a href="#">스팟메뉴2 </a>
            </div>
        </li>
       </ul> 
    </header>
</template>

<script>
export default {
    name: 'HeaderComponent'
}
</script>

<style lang="scss" scoped>

:root {
  --main-color:rgb(51, 136, 51);
  --sub-color:rgb(71, 179, 71);
}

/* 헤더 */

#wrap #header {
  width: 200px;
  height: 850px;
  background: var(--sub-color);
  position: absolute;
  left: 0;
  top: 0;
  z-index: 3;

  > ul {
    width: 100%;

    > li {
      width: 100%;

      &:nth-child(1) {
        height: 100px;
        display: flex;
        align-items: center;
        justify-content: center;
        background: var(--main-color);

        > h1 {
          width: 100%;

          > a {
            display: block;
            width: 100%;

            > img {
              width: 100%;
            }
          }
        }
      }

      &:nth-child(2) {
        padding-top: 30px;

        #nav {
          width: 100%;

          > ul {
            width: 100%;

            > li {
              width: 100%;
              border-bottom: 1px solid rgba(255, 255, 255, 0.2);

              &:first-child {
                border-top: 1px solid rgba(255, 255, 255, 0.2);
              }

              > {
                a.main-btn {
                  display: flex;
                  width: 100%;
                  height: 50px;
                  align-items: center;
                  justify-content: center;
                  color: #fff;
                  font-size: 17px;
                  font-weight: 500;

                  &:hover, &.on {
                    background: var(--main-color);
                  }
                }

                .sub {
                  width: 100%;
                  background: var(--main-color);
                  display: none;

                  .sub-container {
                    width: 100%;

                    ul {
                      width: 100%;

                      li {
                        width: 100%;

                        a {
                          width: 100%;
                          height: 40px;
                          display: flex;
                          align-items: center;
                          justify-content: center;
                          color: #ccc;
                          transition: all 0.3s;

                          &:hover {
                            background: #eee;
                            color: var(--main-color);
                          }
                        }
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }

      &:nth-child(3) {
        .spot-menu {
          width: 100%;
          text-align: center;
          padding-top: 40px;
        }

        a {
          color: #dd0;
          transition: color 0.3s;

          &:hover {
            color: #fff;
          }
        }

        i {
          color: #fff;
          opacity: 0.2;
          margin: 0 7px;
        }
      }
    }
  }
}

</style>