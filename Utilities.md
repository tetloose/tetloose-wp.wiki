## Figure

### TS Helper

`src/components/figure/figure.component.ts`

### PHP

`src/components/figure/figure.php`

```
<?php
$image = get_field( 'image' );

get_template_part(
    'components/figure',
    null,
    array(
        'image' => esc_attr( $image ),
        'styles' => 'css-module',
        'class_names' => 'css-class-names',
        'animation_duration' => 400,
    )
);
?>
```

## iFrames

Pass in a whole iframe and re-build it to fade in.

### TS Helper

`src/components/iframe/iframe.component.ts`

### PHP

`src/components/iframe/iframe.component.ts`

```
<?php
$iframe = get_field( 'iframe' );

get_template_part(
    'components/iframe',
    null,
    array(
        'element' => esc_attr( $iframe ),
        'styles' => esc_attr( $video_partial->styles() ),
        'class_names' => esc_attr( $video_partial->class_names() ),
        'animation_duration' => 400,
    )
);
?>
```

## Content

### PHP Partial

`src/components/partials/partials-content.php`

```
<?php
$content = get_field( 'content' );

get_template_part(
    'components/partials-content',
    null,
    array(
        'styles' => '',
        'class_names' => '',
        'content' => $content,
    )
);
?>
```

## Form

Used with embedded forms.

### PHP Partial

`src/components/partials/partials-form.php`

```
<?php
$form = get_field( 'form' );

get_template_part(
    'components/partials-form',
    null,
    array(
        'styles' => '',
        'class_names' => '',
        'form' => $form,
    )
);
?>
```

## Form

Used to generate social links with icons.

### PHP Partial

```
$social = get_field( 'social' );

get_template_part(
    'components/partials-social',
    null,
    array(
        'styles' => '',
        'class_names' => '',
        'socials' => $social,
        'link_styles' => '',
        'link_class_names' => '',
    )
);
```

## Navigation

Acf Navigation field

### PHP Component

`src/components/navigation/navigation-component.php`

```
<?php
$navigation = get_field( 'navigation' );

get_template_part(
    'components/navigation-component',
    null,
    array(
        'tag' => 'nav',
        'id' => $navigation->ID,
        'styles' => 'main-nav',
        'class_names' => '',
        'ul_styles' => 'main-nav__ul',
        'ul_class_names' => '',
        'aria_expanded' => '',
        'animation' => 'fade-in',
    )
);
?>
```

### TS File

`src/components/navigation/navigation.component.ts`

`this.subNav(this.module, styles['sub-nav__item'], styles['is-active'])` removes unwanted wp class names and populates active states with css module classes.

### Styles

`src/components/navigation/navigation.module.scss`

## Links

Acf Link fields.

### PHP Partial

`src/components/partials/partials-link.php`

```
<?php
$_link = get_field( 'link' );

get_template_part(
    'components/partials-link',
    null,
    array(
        'link' => $_link,
        'styles' => '',
        'class_names' => '',
    )
);
?>
```

## Nav Links

Links with icons instead of text.

### PHP Partial

`src/components/partials/partials-navlink.php`

```
<?php
$prev_post = get_previous_post();
$prev_title = strip_tags( str_replace( '"', '', $prev_post->post_title ) );

get_template_part(
    'components/partials-navlink',
    null,
    array(
        'styles' => '',
        'class_names' => 'u-icon-prev',
        'href' => get_permalink( $prev_post->ID ),
        'title' => $prev_title ? $prev_title : '',
    )
);
?>
```

## Excerpt

Add an excerpt to page / post via **add-posts** component.

The component is styled in `src/components/add-posts/add-posts.module.scss`, the partial can take styles or class names. The post type is automatically added to the partial so you can attach different styles per post type.

### PHP Partial

`src/components/partials/partials-navlink.php`

```
<?php
    get_template_part(
        'components/partials-excerpt',
        null,
        array(
            'styles' => '',
            'class_names' => '',
        )
    );
?>
```

## HTML Grid / Content

TypeScript function to create html grid elements wrapped in a content element.

- `src/element/row.element.ts`
- `src/element/column.element.ts`
- `src/element/content.element.ts`


```
import { row, column, content } from './html'
import { GridDataProps } from './html.types'

const gridData: GridDataProps = [
    {
        body: {
            classNames: 'class-1',
            text: 'Column 1'
        },
        breakPoint: {
            lrg: '1-third'
        },
        classNames: 'col-1'
    },
    {
        body: {
            classNames: 'class-2 class-3',
            text: 'Column 2'
        },
        breakPoint: {
            lrg: '2-third'
        },
        classNames: 'col-2'
    }
]

$HTMLElement.innerHtml = gridData
    .map((col) => {
        const { body, breakPoint, classNames } = col

        return column(
            content(
                body && body.text ? body.text : '',
                body && body.classNames ? body.classNames : ''
            ),
            breakPoint,
            classNames ? classNames : ''
        )
    })
    .join(' ')

```

# Navigation

[ICONS >>](icons)
