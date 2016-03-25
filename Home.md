Welcome to the JS wiki!

## $.Layer
`
 *  $(obj).layer(param, complete).fn() //param = obj, complete = Fn
 *  $(obj).layer() //toggle display
 *  $(obj).layer('show') //show
 *  $(obj).layer('hide') //hide
 *  $(obj).layer('inline-block') //custom display :: inline, table.... etc
 *  $(obj).layer({
 *      a11y: false, //boolean 접근성
 *      blur: false, //boolean 레이어 이외의 body>* 요소에 토글 class
 *      modal:false, //boolean esc 키 컨트롤, 닫기 전에 모든 이벤트 무시
 *      activeClassName : 'layer-active',  //string 레이어가 show 상태일때 부여되는 클래스
 *      closeTrigger : 'layer-close',  //string 닫기버튼 data-trigger="layer-close"
 *      effect: null,  //string or object  효과 'slow','swing', 1000
 *      useJsonExpression:false,  //boolean Plugin jsonExpress 사용 여부
 *      tmpl:null,   //object template useJsonExpression 가 true일 경우만

 *      attrs : {
 *          'role' : 'dialog',
 *          'tabindex': '-1'
 *      },
 *      a11yAttrs : {
 *          'aria-label' : 'modal'
 *      }
 *  }),utilFn() // Closer
 *
 *  Method :
 *      destroy() //obj 제거
 *
 * ===================================================================
`