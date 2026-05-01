# Assets — rochadvogados.com.br

## Favicon (downloaded)

Original site exposes a full favicon set in `<link rel="icon">` and `<link rel="apple-touch-icon">` tags. The build skill should reuse the WP cropped logo as the primary favicon (it is the actual brand mark, the theme set is generic).

| File | Source URL | Size |
|---|---|---|
| `_context/favicon-16.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/favicon/favicon-16x16.png | 16x16 |
| `_context/favicon-32.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/favicon/favicon-32x32.png | 32x32 |
| `_context/apple-touch-icon-152.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/favicon/apple-touch-icon-152x152.png | 152x152 |
| `_context/apple-touch-icon-300.png` | https://rochadvogados.com.br/wp-content/uploads/2019/01/cropped-Rocha-Advogados-Logo-300x300.png | 300x300 (preferred for `favicon.svg` slot since it carries the actual blue + black R mark) |

## Logo (downloaded)

The wordmark is "ROCHA" in heavy black sans-serif with a smaller "ADVOGADOS" caption beneath, paired with a black geometric R mark accented by a bold royal-blue stroke. Use over white or near-black. Has no light-on-dark variant on the source site.

| File | Source URL | Dimensions |
|---|---|---|
| `_context/logo-header.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/rocha-logo-header.png | 319x80 |
| `_context/logo-mobile.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/roch-advogados-logo-mobile.png | 219x55 |
| `_context/logo-footer.png` | https://rochadvogados.com.br/wp-content/themes/rocha/assets/images/rocha-logo-footer.png | 342x90 |

The 300x300 cropped version is just the R mark (no wordmark) and works as a square avatar / favicon.

## Hero image — none usable

The original site lazy-loads a placeholder PNG (`roch-advogados-placeholder.png`) and never paints a real hero photo. The build skill should generate or compose a hero from:
- Geometric / abstract treatment of the R mark (preferred, keeps brand)
- Gradient + brand colors with confident typography
- Or a stock courtroom / city skyline of Goiânia (least preferred, generic)

Do NOT reference the original placeholder URL.

## Differential graphics (reference only, do not embed)

These PNGs encode the firm's proof points as flat marketing tiles. The build skill should re-render them as native HTML/CSS components, not include the originals.

- https://rochadvogados.com.br/wp-content/uploads/2024/03/atuamos-em-mais-de-5-mil-processos.png
- https://rochadvogados.com.br/wp-content/uploads/2024/03/estamos-no-mercado-ha-mais-de-10anos.png
- https://rochadvogados.com.br/wp-content/uploads/2024/03/ja-recebemos-mais-de-10-milhoes-de-reais.png
- https://rochadvogados.com.br/wp-content/uploads/2024/03/atendemos-em-todo-o-brasil.png
- https://rochadvogados.com.br/wp-content/uploads/2024/03/atendemos-clientes-que-residem-fora-do-brasil.png
- https://rochadvogados.com.br/wp-content/uploads/2024/03/nossos-diferenciais.png

## Reference screenshots (S3, original site, before redesign)

- Mobile: https://mockingbird-tech.s3.us-east-1.amazonaws.com/screenshots/rochadvogados.com.br-mobile.png
- Desktop: https://mockingbird-tech.s3.us-east-1.amazonaws.com/screenshots/rochadvogados.com.br-desktop.png
