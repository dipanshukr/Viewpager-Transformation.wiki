![Fade Out](https://github.com/dipanshukr/Viewpager-Transformation/blob/master/Extras/Fade%20Out.gif)
```java
public class FadeOutTransformation implements ViewPager.PageTransformer{
    @Override
    public void transformPage(View page, float position) {

        page.setTranslationX(-position*page.getWidth());

        page.setAlpha(1-Math.abs(position));


    }
}
```