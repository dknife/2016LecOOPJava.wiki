<h2><a href="http://dknife.github.io">강영민 홈페이지로 돌아가기</a></h2>

###2016-1학기 동명대학교 게임공학과

###객체지향 프로그래밍 (Java) 수업
--------------------------------

수업의 목표: Java를 이용하여 객체지향 프로그래밍의 개념을 이해한다.

[[성적확인|2016_OOP_Scores]]

#### 강의 교재

명품 자바 에센셜 - 황기태 - 생능출판사

명품 Java Programming - 황기태, 김효수 - 생능출판사

------------------

------------------

#### 실습 1 - JDK 사용

[실습1-1](https://github.com/dknife/2016LecOOPJava/blob/master/ExCodes/Ex01_Mult/src/Mult.java)

작업할 폴더 $myFolder를 정한다. 그곳으로 이동하여 HelloJava.java 코드를 작성한다.
```
$myFolder> dir
HelloJava.java
$myFolder> javac HelloJava.java
$myFolder> dir
HelloJava.class
HelloJava.java
$myFolder> java HelloJava
Program Says Hello Java
$myFolder> javap -c HelloJava > HelloJava.bc
$myFolder> type HelloJava.bc
Compiled from "HelloJava.java"
public class HelloJava {
  public HelloJava();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: getstatic     #2                  // Field java/lang/System.out:Ljava/io/PrintStream;
       3: ldc           #3                  // String Hello World
       5: invokevirtual #4                  // Method java/io/PrintStream.println:(Ljava/lang/String;)V
       8: return
}
```
#### 실습 2 - 기본 프로그래밍

[[OOP2015실습2-1|OOP2015실습2-1]] Math 클래스 사용하기

[[OOP2015실습2-2|OOP2015실습2-2]] 시스템 입력 읽고 출력하기 

[[OOP2015실습2-3|OOP2015실습2-3]] 스캐너 입력 처리 예


#### 실습 3 - 반복문

[[OOP2015실습3-1|OOP2015실습3-1]] for문 활용 (SumUptoN)

[[OOP2015실습3-2|OOP2015실습3-2]] for를 활용한 평균 구하기

[[OOP2015실습3-3|OOP2015실습3-3]] 중첩된 for문으로 구구단 출력

[[OOP2015실습3-4|OOP2015실습3-4]] 2차원 배열 활용하기 (연평균 매출, 분기별 매출 평균 구하기)

[[OOP2015실습3-5|OOP2015실습3-5]] 간단한 커맨드 라인 계산기

#### 실습 4 - 클래스와 객체

[[OOP2015실습4-1|OOP2015실습4-1]] 간단한 클래스 객체 배열

[[OOP2015실습4-2|OOP2015실습4-2]] 몇 개의 클래스와 오버로딩 연습

#### 실습 5 - 상속

[[OOP2015실습5-1|OOP2015실습5-1]] 간단한 상속

[[OOP2015실습5-2|OOP2015실습5-2]] 업캐스팅과 다운캐스팅 예제

[[OOP2015실습5-3|OOP2015실습5-3]] 추상 클래스


#### 실습 6 - 객체의 비교

[[OOP2015실습6-1|OOP2015실습6-1]] 객체의 비교


#### 실습 7 - 

<img src=https://github.com/dknife/201501LEC_OOP_JAVA/blob/master/images/moonPhase.PNG width=100>
[[과제 6 풀이|OOP2015Asgnmt6]] 달의 위상 구하기

실습 문제

영어 단어와 우리말 의미의 쌍을 HashMap을 이용하여 입력받아 간단한 사전을 구현한다.
```
> (1.입력  2.검색 3.가장 긴 단어 찾기)
> 1
> apple 사과
> (1.입력  2.검색 3.가장 긴 단어 찾기)
> 1
> java 애물단지
> (1.입력  2.검색 3.가장 긴 단어 찾기)
> 2
> java
> 애물단지
> (1.입력  2.검색 3.가장 긴 단어 찾기)
> 3
> longest word = apple
```
[[OOP2015실습7-2|OOP2015실습7-2]] 컬렉션 활용


#### 실습 8 - 입출력 스트림과 파일 입출력

[[OOP2015실습8-1|OOP2015실습8-1]] 파일 출력 예제

[[OOP2015실습8-2|OOP2015실습8-2]] 파일의 내용을 복사 (암호화하여 복사)

[[OOP2015실습8-3|OOP2015실습8-3]] 파일의 내용을 암호화하고 복호화하는 프로그램

#### 실습 9 - 스윙을 이용한 GUI

[[OOP2015실습9-1|OOP2015실습9-1]] 스윙 프레임 띄우기

[[OOP2015실습9-2|OOP2015실습9-2]] 그리드 레이아웃

[[OOP2015실습9-3|OOP2015실습9-3]] ActionListener 사용 예제

[[OOP2015실습9-4|OOP2015실습9-4]] MouseListener 사용 예제

#### 실습 10 - 이벤트 처리 계속

[[OOP2015실습10-1|OOP2015실습10-1]] KeyEvent 1 (입력 키 출력)

[[OOP2015실습10-2|OOP2015실습10-2]] KeyEvent 2 (방향키로 레이블 위치 조정하기)

<img src=https://github.com/dknife/201501LEC_OOP_JAVA/blob/master/images/SwingEx.PNG width=100>
[[OOP2015실습10-3|OOP2015실습10-3]] 다양한 버튼과 컴포넌트 공통 메소드 사용하기


#### 실습 11 - 이미지를 활용한 스윙 컴포넌트

[[OOP2015실습11-1|OOP2015실습11-1]] 이미지 레이블 띄우기

<img src=https://github.com/dknife/201501LEC_OOP_JAVA/blob/master/images/radioButtonEx.PNG width=100>
[[OOP2015실습11-2|OOP2015실습11-2]] 라디오 버튼 선택에 따라 이미지가 표시되기

[[OOP2015실습11-3|OOP2015실습11-3]] 슬라이더바 활용하기

#### 실습 12 - Thread 실습

[[OOP2015실습12-1|OOP2015실습12-1]] 타이머 스레드 실습

[[OOP2015실습12-2|OOP2015실습12-2]] 스레드의 정보 얻어 표시하기

[[OOP2015실습12-3|OOP2015실습12-3]] synchronized를 이용한 스레드 동기화

#### 실습 13 - Thread 실습

[[OOP2015실습13-1|OOP2015실습13-1]] Wait-Notify를 이용한 쓰레드 동기화 준비 코드

[[OOP2015실습13-2|OOP2015실습13-2]] Wait-Notify를 이용한 쓰레드 동기화

------------------

#### 프로그래밍 테스트 1 (4/15)
1. Scanner 등을 활용하여 모두 몇 개의 도형이 입력될 것인지를 정수로 입력 받는다.

2. 입력된 정수 개수 만큼의 도형 정보 입력을 받는다. 각각의 도형 정보는 다음과 같은 방식으로 받는다.

    2.1 도형의 유형 (삼각형, 사각형, 원)

    2.2 도형에 필요한 정보 (유형에 따라 다른 입력)

3. 입력된 모든 도형의 정보 출력

4. 도형의 면적 합을 출력

[[OOP2015코딩테스트-1 답안 예시|OOP2015코딩테스트-1 답안 예시]] 

#### 프로그래밍 테스트 2 (5/6)

파일을 입력 암호에 따라 암호화/복호화하는 프로그램을 작성하라.

[[코딩 테스트 2 답안 예시|OOP2015실습8-3]]

#### 프로그래밍 테스트 3 (5/20)

스윙 컴포넌트를 활용하여 간단한 계산기 프로그램을 작성하라.

#### 프로그래밍 테스트 4 (6/10)

<img src=https://github.com/dknife/201501LEC_OOP_JAVA/blob/master/images/finalTest.png width=150>

클릭하면 열어 볼 수 있는 이미지 카드를 배치하고, 두 장을 열어 같으면 펼쳐 놓고,
다르면 다시 덮는 메모리 게임을 만들어 보라. 이때 남은 시간이 변경되면서 표시되어야 한다.
시간이 종료되면 게임은 끝난다.
 
--------------------

#### 숙제 1

각자 자신의 집 컴퓨터에 JDK를 설치하고, 자신의 이름을 출력하는 프로그램을 작성한다.  컴파일과 실행은 명령창에서 이루어지도록 하라. 그 결과를 캡쳐하여 프린트한 문서를 제출한다.

#### 숙제 2

Scanner 클래스를 이용하여 밑변과 높이를 입력하면 빗변의 길이를 계산하는 프로그램을 작성하라.


#### 숙제 3

Program Arguments를 이용하여 간단한 Command-line 계산기를 만들라.
<pre>
% java Calc 5 + 6
11.0
% java Calc 5 x 6
30.0
% java Calc 6 / 2
3.0
</pre>

#### 숙제 4

실습코드 4-2를 "상속"을 이용하여 간결하게 개선하라.

#### 숙제 5

자바는 다중 상속을 지원하지 않는다. 다중 상속을 지원할 경우 어떤 문제가 있어서 금지하는지 조사하라.
그리고, 인터페이스의 경우는 왜 다중 상속을 지원해도 문제가 되지 않는지도 조사하라.

#### 숙제 6

날짜를 입력하면 그 날짜의 달이 어떤 상태에 있는지 출력하는 프로그램을 작성하라.


#### 숙제 7

파일 암호화/복호화 관련 수시고사 내용을 완성하지 못한 사람들은 이를 과제로 구현해 오라.

#### 숙제 8

텍스트 필드 컴포넌트에 데이터를 입력하면, 이 데이터를 출력하는 프로그램을 작성하라.
예) 이름: text field 에서 text field에 "강영민"을 입력하면 "강영민씨 반갑습니다"를 화면에 쓴다.

#### 숙제 9

임의의 선을 하나 그리고, 이 선의 굵기와 길이를 두 개의 슬라이더로 조작하는 프로그램을 작성하라.

-------------------

#### 강의 노트 

[강의 1 - 자바 소개와 Eclipse 설치] 
(https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/01_JavaIntro.pdf)

[강의 2 - 자바 기본 프로그래밍](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/02_JavaBasicProgramming.pdf)

[강의 3 - 반복문, 배열, 예외처리](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/03_LoopArrayException.pdf)

[강의 4 - 클래스와 객체의 이해] (https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/04_ClassAndInstance.pdf)

[강의 5 - 상속의 이해] (https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/05_InheritancePolymorphism.pdf)

[강의 6 - 패키지](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/06_Packages.pdf)

[강의 7 - 제너릭과 컬렉션](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/07_GenericAndCollection.pdf)

[강의 8 - 중간고사]

[강의 9 - 입출력 스트림과 파일](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/08_Stream_InOutFile.pdf)

[강의 10 - 스윙을 이용한 GUI 구성](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/09_AWT_SWING.pdf)

[강의 11 - 이벤트 처리](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/10_EventHandling.pdf)

[강의 12 - 스윙 컴포넌트 활용](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/11_SwingAndEvent.pdf)

[강의 13 - 자바 그래픽](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/12_Graphic.pdf)

[강의 14 - 스레드와 멀티태스킹](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/13_ThreadMultitask.pdf)

[강의 15 - 기말고사]

[참고자료 1 - 고급 스윙 활용](https://github.com/dknife/201501LEC_OOP_JAVA/blob/master/LectureNotes/14_AdvancedSwing.pdf)

[참고자료 2 - 애플릿과 멀티미디어](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/15_AppletAndMultimedia.pdf)

[참고자료 3 - 네크워크](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/16_Network.pdf)

[참고자료 4 - JDBC](https://github.com/dknife/201501LEC_OOP_JAVA/raw/master/LectureNotes/17_JDBC.pdf)

------------------


#### [참고] JDK 설치와 명령창에서 자바 코드 컴파일/실행하기.


1. JDK를 설치한다.
	JDK 위치
	C:\Program Files\Java\jdk1.8.0_40\bin
2. 시스템 설정 - 고급시스템 설정 - 환경변수
	PATH 변경
	기존의 PATH;C:\Program Files\Java\jdk1.8.0_40\bin
3. 명령창을 새로 띄운다.

4. 내 프로그램을 작성할 곳으로 이동한다.
	% cd .\JavaProgram\MyJava

5. 프로그램을 작성한다.
	% notepad HelloJava.java  (소스코드의 이름은 클래스 이름과 일치해야 함)
	예:
<pre>
	public class HelloJava {
		public static void main(String[] args) {
			System.out.println("hello java");
		}
	}
</pre>
6. 컴파일 한다.
	% javac HelloJava.java

7. 실행한다.
	% java HelloJava