Welcome to the JS wiki!

## $.Layer
$(obj).layer(param, complete).method() //param = obj, complete = Fn
레이어 컨트롤 + 확장 기능이 있는 jQuery 플러그인입니다.

	$(obj).layer(param, complete).fn() //param = obj, complete = Fn
	$(obj).layer() //toggle display
	$(obj).layer('show') //show
	$(obj).layer('hide') //hide
	$(obj).layer('inline-block') //custom display :: inline, table.... etc
	$(obj).layer({
		display: false, //false = toggle or 'block', 'none', 'inline', 'inline-block' ...
		blur: false, //boolean 레이어 이외의 body>* 요소에 토글 class
		modal:true, //boolean esc 키 컨트롤, 닫기 전에 모든 이벤트 무시
		align: false, // 레이어 출력위치 'top left', 'middle center', '50% 20%'
		activeClassName : 'layer-active', //string :: 레이어가 show 상태일때 부여되는 클래스
		closeTrigger : 'layer-close',  //string :: 닫기버튼 data-trigger="layer-close" or 셀랙터
		effect: false, //string or object ::  효과 duration, easing
		a11y: false, //boolean :: 접근성 aria 관련
		useJsonExpression:false,  //boolean ::  json 데이터 출력여부
		jsonData:false,  //obj||String ::  jsonExpress data
		jsonTmpl:false  //obj ::  jsonExpress template
	}),utilFn() // Closer

	Method :>
	    destroy() //obj 제거
	    getSize() //크기 값 리턴


## $.jsonExpress
jQuery Plugin :: jsonExpression 0.9
json 데이터를 돔 형태로 파싱하거나 dom생성을 쉽게 하는 jQuery 플러그인입니다.
주로 하이브리드 앱 제작시 또는 data와 view가 분리되는 경우에 쓰시면 됩니다. dom 생성은 편한 방식으로 아무렇게나...

	jsonData = "./data.json"
	jsonparams = {
		page:'127',
		sq:'free'
		}
		var expressionJson = function(){
		return [
			'li', {className: 'li'}, [
				'span', {className: 'num'}, this.num,
				'a', {href:this.link}, [
					'img', {src: this.img}, null,
					'span', {className:'subject', id:'spanID'},this.subject
				],
			'span', {className: 'date'}, this.date
			]

		]
	}