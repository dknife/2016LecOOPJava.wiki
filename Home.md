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

#### 실습 1 - JDK 사용

[[OOP2015실습1-1|OOP2015실습1-1]] Java Program 테스트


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