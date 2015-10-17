类似于c++ boost中bind函数的golang使用版本,由于golang语言限制,性能确实会比直接调用下降很多使用方式例子如下:
1.调用是传入参数情况
func test1(t *testing.T, hh string) {

}

func TestCall(t *testing.T) {
	f := Bind(test1, P_1, "haha")
	f.Call(t)
}

f.Call(t)会调用到函数test1 ,P_1表示占位符,最多支持9个占位符函数,如果需要增加需要看源码进行增加,占位符的数目决定了f.Call传入参数的数目.

2.传入两个占位符情况
func TestCall2(t *testing.T) {
	f := Bind(test1, P_1, P_2)
	f.Call(t, "test2")
}
如果上例中 f := Bind(test1, P_2,P_1) 那么f.Call("test2",t)


