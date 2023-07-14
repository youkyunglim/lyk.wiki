```
---
layout: post
title: [IOSF] 공통코드
name: youkyunglim
categories: [Framework]
tags: [IOSF, Framework]
abstract: [IOSF] 공통코드
---
```
# 코드값 로딩 
## 초기화
- `%project%\src\main\java\iosf\com\sys\IosfContextListener.java` : server 구동 시 초기화 해준다.

```java
public synchronized void contextInitialized(ServletContextEvent contextEvent) {

    context = contextEvent.getServletContext();

    // System Initialized
    try {
        new Configs(context);
        new Codes(context);  
    } catch (Exception e) {
        e.printStackTrace();
    }
    
}

```
## .java
> 태그를 처리하는 클래스 
- `OptionTag.java` - SimpleTagSupport를 상속받아 doTag()를 오버라이딩
```java
@Override
public void doTag() throws JspException, IOException {

    JspWriter out = getJspContext().getOut();

    String html = "";

    try {
        if (!StringUtils.isEmpty(cd)) {
            if (StringUtils.isEmpty(conjunction)) {
                if (!lang) {
                    html = Functions.getCode(upcd, cd);
                } else {
                    html = Functions.getMessage("code." + upcd + "." + cd);
                }
            } else {
                for (int i = 0; i < cd.split(conjunction).length; i++) {
                    html += (StringUtils.isEmpty(html) ? "" : ", ") + Functions.getCode(upcd, cd.split(conjunction)[i]);
                }
            }
        }
        out.print(html);
    } catch (Exception e) {
        out.print(Functions.getMessage("errors.code.notfound") + " : " + cd);
        e.printStackTrace();
    }

    super.doTag();
}
```
  
## .tld
> 태그에 대한 정보를 정의
- `iosf-functions.tld` 
```xml
<tag>
    <name>code</name>  <!-- 태그명 -->
    <tag-class>iosf.com.support.taglib.CodeTag</tag-class>  <!-- 클래스파일 -->
    <body-content>empty</body-content>  <!-- 몸체가 없는 태그 -->
    <attribute>  <!-- 속성 정의 태그 -->
        <name>upcd</name>   
        <required>true</required>
        <rtexprvalue>true</rtexprvalue>
        <type>java.lang.String</type>
    </attribute>
</tag> 
```


## .jsp
> JSP taglibs.jspf에 iosf-functions.tld 포함
- `<%@ taglib prefix="iosf" uri="/WEB-INF/tlds/iosf-functions.tld"%>`
- `<prefix:태그명` 형식으로 사용
- 예 : <iosf:code upcd="yn"/>
     

# Reference
- https://keichee.tistory.com/320
- https://dololak.tistory.com/749
				 



















