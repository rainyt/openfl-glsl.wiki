## 简介
当前库可以使用Haxe编写GLSL，尽管没有完全支持GLSL的所有语法，但在基础的着色器上使用已足够，如果需要其他新的支持，请创建问题告诉我。
当前库原本是为了简化OpenFL的Shader编写而创建，但目前，已经支持不依赖OpenFL也可以生成出GLSL，简单的例子：

## 
```haxe
package glsl;

import VectorMath;

function float(a:Dynamic):Dynamic{
	return a;
}

/**
 * 使用Haxe转换为GLSL，通过fragmentSource和vertexSource进行访问，如果带@:debug，编译时会产生GLSL日志
 */
@:debug
class Haxe2GLSL extends BaseGLSL {
        public static function main():Void
        {

        }

	@:attribute public var a:Vec2;

	@:define("TEXT 1")
	public function fragment():Void {
		time++;
		--time;
		if (!(time > 10 || time < 30 && time != 0)) {
			this.gl_FragColor = vec4(float(TEXT), 1., 0., 1.);
		} else if (time == 0) {
			gl_FragColor = vec4(1, 1, 0.5, 1);
		} else {
			gl_FragColor = vec4(1, 1, 1, 1);
		}
		var w:Float = 0;
		while (w < 100) {
			for (i in 0...10) {
				w++;
			}
		}
		// Int
		var w2 = 1;
		// Float
		var w3 = 1.;
		w3 += abc;
	}

	public function vertex():Void {
		this.gl_Position = vec4(1, 1, 1, 1);
	}
}

@:autoBuild(glsl.macro.GLSLCompileMacro.build("glsl"))
class BaseGLSL {
	@:uniform public var time:Float;

	@:uniform public var mouse:Vec2;

	@:uniform public var resolution:Vec2;

	@:glsl public var abc:Float;

	@:glsl public var b:Bool;

	/**
	 * 最终值输出
	 */
	public var gl_FragColor:Vec4;

	/**
	 * 最终顶点坐标输出
	 */
	public var gl_Position:Vec4;
}
```
## 编译并输出GLSL
创建一个hxml文件：
```hxml
--class-path Source
--main HaxeBuild
--library vector-math
--library openfl-glsl
-D output=./shaders
```
## 编译它
```shell
haxe build.hxml
```
## GLSL最终结果
```glsl
#define TEXT 1
uniform float time;
uniform vec2 resolution;
uniform vec2 mouse;
bool b;
float abc;
void main(void){
  time++;
  --time;
  if(!(time>10. || time<30. && time!=0.)){
    gl_FragColor=vec4(float(TEXT),1.,0.,1.);
  }else{
    if(time==0.){
      gl_FragColor=vec4(1.,1.,0.5,1.);
    }else{
      gl_FragColor=vec4(1.,1.,1.,1.);
    };
  }
  float w=0.;
  while(w<100.){
    for(int i = 0;i<10;i++){
      w++;
    }
  }
  int w2=1;
  float w3=1.;
  w3+=abc;
}
```
## 更多的例子
https://github.com/rainyt/openfl-glsl-samples
