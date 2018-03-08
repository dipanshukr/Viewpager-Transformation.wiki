Depth Transformation

```java
@Override
    public void transformPage(View page, float position) {

        if (position < -1){    // [-Infinity,-1)
            page.setAlpha(0);
        }
        else if (position <= 0){    // [-1,0]
            page.setAlpha(1);
            page.setTranslationX(0);
            page.setScaleX(1);
            page.setScaleY(1);
        }
        else if (position <= 1){    // (0,1]
            page.setTranslationX(-position*page.getWidth());
            page.setAlpha(1-Math.abs(position));
            page.setScaleX(1-Math.abs(position));
            page.setScaleY(1-Math.abs(position));
        }
        else {    // (1,+Infinity]
            page.setAlpha(0);
        }
    }
```