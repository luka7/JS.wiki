Welcome to the JS wiki!

## $.Layer



	$(obj).layer(param, complete).fn() //param = obj, complete = Fn
	$(obj).layer() //toggle display
	$(obj).layer('show') //show
	$(obj).layer('hide') //hide
	$(obj).layer('inline-block') //custom display :: inline, table.... etc
	$(obj).layer({
	    display: false,
            blur: false, //boolean 레이어 이외의 body>* 요소에 토글 class
            modal:false, //boolean esc 키 컨트롤, 닫기 전에 모든 이벤트 무시
            align: false, // 레이어 출력위치
            activeClassName : 'layer-active',  //string 레이어가 show 상태일때 부여되는 클래스
            closeTrigger : 'layer-close',  //string 닫기버튼 data-trigger="layer-close" or 셀랙터
            effect: false,  //string or object  효과 duration, easing  todo {show, hide}
            useJsonExpression:false,  //boolean json 데이터 출력여부
            tmpl:null,   //object template useJsonExpression 가 true 일 경우만
            a11y: true //boolean 접근성
	})&&utilFn() // Closer


	Method :
	    destroy() //obj 제거


