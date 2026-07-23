---
name: vml
description: Microsoft VML (Vector Markup Language) reference — legacy IE vector-drawing XML/HTML markup (v:oval, v:rect, v:line, v:shape, fill/stroke/shadow/skew/extrusion, coordsize/coordorigin, formulas/path attribute). Use when user asks about VML syntax, elements, attributes, data types, or old IE vector-graphics markup.
---

# VML (Vector Markup Language) — tam referans

Tek dosya, self-contained. Dış dosya/dizin referansı yok — tüm 352 kaynak sayfa (element, attribute, data type, tutorial, object model) aşağıda gömülü.

## Kurallar

- Bu dosyadaki her şey birebir MSDN VML arşivinden. VML kullanım dışı (IE9+ deprecated) — yeni proje için SVG öner, ama legacy VML kodu okuma/yazma/debug için aşağıdaki içerik otoriter kaynak.
- Belirli attribute/element sorusu geldiğinde bu dosya içinde ilgili `##` başlığı ara (başlık = orijinal dosya adından türetilmiş, örn. `color :: fill :: vml` = fill elementinin color attribute'u).
- Attribute isimlendirme deseni iki türlü: element'e özgü (`{attr} :: {element} :: vml`) ve genel/tekil (`msdn online vml {attr} attribute`).
- Kod örnekleri (` ``` ` blokları) değiştirmeden aynen kullan/göster.

## Hızlı başlangıç

```html
<style>v\: * { behavior:url(#default#VML); display:inline-block }</style>
<xml:namespace ns="urn:schemas-microsoft-com:vml" prefix="v" />
<v:oval style="width:100pt;height:50pt" fillcolor="red"></v:oval>
```

## İçerik sırası

1. Genel bakış, SSS, temel veri türleri (index, FAQ, basic-vml-types, vml-data-types)
2. Öğretici — Web Workshop serisi (drawing/positioning/scaling/coloring/grouping/local-coordinate-space/predefined-shapes/appendix + alt-element sayfaları)
3. Tam nesne modeli referansı (tüm element/attribute/method tek belgede)
4. Elementler (`oval`, `rect`, `roundrect`, `line`, `polyline`, `curve`, `arc`, `shape`, `shapetype`, `group`, `fill`, `stroke`, `shadow`, `skew`, `extrusion`, `imagedata`, `formulas`, `f`, `handles`, `locks`, `path`, `textbox`, `textpath`, `image`, `h`, `vmlframe`)
5. Element'e özgü attribute'lar (fill/stroke/shadow/skew/callout/extrusion/imagedata/textpath/lock/vmlframe/path/textbox/line/curve/h/shape/image altında gruplu)
6. Genel/tekil attribute'lar (217 sayfa, alfabetik)
7. Data type'lar ve ek konular (VgColor, VgTriState, VgLength, VgFraction, VgAngleInDegrees, IVgPoints, IVgVector2D, IVgAdjustments, Units, Introduction)

Aşağıdan itibaren her bölüm `---` ile ayrılır, başlık orijinal dosya adını taşır.

---

## index
`index.md`

					

					

Vektör İşaretlemesi Dili (VML), Web'de hem üretkenlik kullanıcılarının hem de grafik tasarım uzmanlarının gereksinimlerini karşılayan yüksek kaliteli vektör grafikleri için XML tabanlı bir değişim, düzenleme ve teslim biçimidir.

VML şu anda Microsoft Internet Explorer sürüm 5.0 veya üzeri tarafından desteklenmektedir.

VML, W3C'ye Web'de vektör grafikleri için standart olarak önerilmiştir (bkz. [Vektör İşaretlemeyi Dili (VML)](https://www.w3.org/TR/NOTE-VML)). Microsoft, XML tabanlı teknolojilerin geliştirilmesinde ve uygulanmasında lider sektör iş ortaklarıyla (AutoDesk, Hewlett-Packard, Macromedia, Visio) ve Web tabanlı standartları geliştirmek için W3C ile birlikte çalışmaya devam etmektedir. Web'de vektör grafikleri için tek bir standart biçime geçmek için W3C ile çalışmayı bekliyoruz.

VML, Microsoft Office 2000 veya üzeri tarafından da desteklenir. VML grafikleri oluşturmak için Microsoft Word, Microsoft Excel ve Microsoft PowerPoint kullanılabilir.

### VML kullanma

Web sayfalarınızda VML kullanmak için, aşağıdaki kodda gösterildiği gibi VML davranışını içeri aktarmak için bir stil öğesi kullanın.

```
<style>v\: * { behavior:url(#default#VML); display:inline-block }</style>
```
Ardından, aşağıdaki kod örneğinde gösterildiği gibi VML ad alanını bildirin.

```
<xml:namespace ns="urn:schemas-microsoft-com:vml" prefix="v" />
```
Son olarak, görsel efektlerini tanımlamak için VML öğeleri ekleyin. Örneğin, aşağıdaki VML kodu kırmızı bir oval oluşturur.

```
<v:oval style="width:100pt;height:50pt" fillcolor="red">
</v:oval>
```
Notlar

Katı mod belgeleri kullanırken en iyi sonuçları elde etmek için işaretlemenizin geçerli ve iyi biçimlendirilmiş olduğundan emin olun. Daha fazla bilgi için lütfen !DOCTYPE başvuru sayfasına bakın.

### VML'nin avantajları

- VML, üretkenlik kullanıcıları ve yazarları için yazmayı kolaylaştırır. Çok çeşitli üretkenlik ve tasarım uygulamaları arasında vektör grafiklerinin değişimini (kesme ve yapıştırma yoluyla) ve daha sonra düzenlenmesini kolaylaştırır.
- VML daha hızlı grafik indirmeleri ve daha iyi bir kullanıcı deneyimi sağlar. Yüksek kaliteli, tamamen tümleşik, ölçeklenebilir vektör grafiklerinin açık metin tabanlı biçimde Web'e teslim edilmesini sağlar. VML grafikleri, grafiklere dış dosyalar olarak başvurmak yerine HTML sayfasıyla satır içi olarak sunulur ve kullanıcı etkileşimiyle etkileşim kurmalarına ve ölçeklendirmelerine olanak tanır.
- VML açık ve standartlara dayalıdır. XML tabanlı bir biçimdir. XML 1.0, Web'de yapılandırılmış verileri açıklamaya yönelik açık, basit, metin tabanlı bir dildir ve görüntüleme için HTML'yi tamamlar. VML, stil bilgilerini ve 2-B konumlandırmayı belirten Basamaklı Stil Sayfaları 2.0 (CSS) gibi diğer W3C standartlarının yanı sıra geliştiricilerin sayfa öğeleriyle nesne olarak tutarlı bir şekilde etkileşim kurmasını sağlayan Belge Nesne Modeli'ni (DOM) de destekler.

### Ek bilgi için

Aşağıdaki bağlantılara bakın:

- VML hakkında sık sorulan soruların yanıtları için bkz. [VML SSS](frequently-asked-questions-about-vml.html).
- Web sayfalarında VML kullanımıyla ilgili öğretici için bkz. [Web Sayfalarında VML Kullanma](web-workshop---specs---standards----how-to-use-vml-on-web-pages.html), bu da W3C'ye sunulan[VML belirtimini](https://www.w3.org/TR/NOTE-datetime.html)tamamlar.
- VML veri türleri hakkında bilgi için [Temel VML Türleri](basic-vml-types.html)belgesine bakın.
- VML'yi etiketlerle ve betiklerle nasıl kullanacağınızla ilgili bilgiler dahil, tam VML başvurusu için bkz. [VML Başvurusu](msdn-online-vml-introduction.html).

---

## frequently asked questions about vml
`frequently-asked-questions-about-vml.md`

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

## Does VML compete with GIF and PNG?

No. Both GIF and PNG are raster (or bit-mapped) formats that can be used to store vector graphics. Raster formats store every pixel, whereas vector formats such as VML use mathematical descriptions or outlines to describe the graphics. Vector graphics stored in a vector-based format are more compact than those stored in raster formats, resulting in faster download times for Web users.

In addition, VML graphics are delivered inline to the HTML page rather than relying on external files, as is the case with GIF and PNG today. This allows VML graphics to scale and interact with other Web page elements as the page is resized, thus improving the end-user experience.

![back to top](images/top.gif) Back to top

 Back to top

## Why is Microsoft supporting another XML-based standard when XML is hardly in use and is young enough as it is?

XML is a powerful yet simple way to represent structured data on the Web, and fully complements HTML for display. VML is one example of the many application-specific, XML-based formats that will be developed and implemented in the coming months. For instance, in the next version of Office, VML will be used to annotate HTML documents -- to preserve formatting information of Office Art graphics between the native Office file format and HTML, thus enabling Office users to switch seamlessly between the two formats.

![back to top](images/top.gif) Back to top

 Back to top

## Who will support VML?

We expect many vendors to support VML. For example, Autodesk, Hewlett-Packard, Macromedia, and VISIO have pledged support for VML in future versions of their products. Microsoft has pledged support for VML in future versions of its platforms such as Internet Explorer. In addition, VML will be used in the next generation of Office to enable "round-tripping" between the Office format and HTML.

![back to top](images/top.gif) Back to top

 Back to top

## Does VML support animation?

No, it currently doesn't. However, we are working with our VML partners to add animation capability into the VML format. Since VML is based on XML, the tag set can be easily extended for additional functionality.

![back to top](images/top.gif) Back to top

 Back to top

## Does VML replace Macromedia Flash? Didn't Macromedia just submit their Flash format for vector graphics to the W3C?

No. VML is a text-based interchange and delivery format for vector graphics, whereas Flash is a binary format for the delivery of vector-based graphics and animation.

Macromedia did not submit their file format to the W3C. However, they did open their file format up for application developers, Web developers and end users. See [https://www.macromedia.com](https://www.macromedia.com) for more information.

---

## basic vml types
`basic-vml-types.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

**Contents**

## Introduction

This proposal uses a small number of basic types, listed in the table below.

| Type | Element | Fundamental Representation | Description | 
|---|---|---|---|
| [boolean](basic-vml-types.html#boolean) | 1 bit | A boolean value: true or false. | |
| [fraction](basic-vml-types.html#fraction) | number 2 6 | A numeric value, scaled by 2 6 (65536) and stored as a signed integer. | |
| [ordinate](basic-vml-types.html#ordinate) | 30-bit integer plus sign | Part of a coordinate (e.g., in a path ), the values defined by coord. | |
| [length](basic-vml-types.html#length) | [EMU](basic-vml-types.html#length) | A physical length, such as the width of a line or the size of a font. | |
| [measure](basic-vml-types.html#measure) | EMU or number 2 6 | Either a physical length, including a number of device pixels, or a fraction of some other quantity. | |
| [angle](basic-vml-types.html#angle) | degrees 2 6 | An angle; positive is clockwise. | |
| [color](basic-vml-types.html#color) | [c](basic-vml-types.html#color) | complex | An element that allows a color to be derived. | 
| [font](basic-vml-types.html#font) | [font](basic-vml-types.html#font) | complex | A description of a font. | 
| [bitmap](basic-vml-types.html#bitmap) | [bitmap](basic-vml-types.html#bitmap) | href | A reference to an external picture file. | 
| [vector](basic-vml-types.html#vector) | [v](basic-vml-types.html#vector) | complex | A description of a vector path | 

The "fundamental representation" is the highest precision representation that the proposal requires a conforming implementation to maintain; data will be lost if the implementation is not able to represent the data to the precision required. The color, font, and vector types correspond to elements which themselves have structure -- in a sense, they are not basic types; however, it is convenient to treat them as such within this proposal.

Each non-complex basic type has an associated element of the same name. These element names are reserved and may not be used for any other purpose within extensions, even if the use is within an onview="skip" extension element. Because of this, it is possible for an implementation that encounters unknown XML to provide efficient internal storage of the unknown XML as long as the values are enclosed in the "type" elements.

```
<new:tag>1.578</new:tag>
<new:tag><v:fraction>1.578</v:fraction></new:tag>
```
In the first example above, the string "1.578" must be stored as a sequence of characters (the implementation does not know whether it is a string or a number); in the second example, the fraction element indicates that the content is a number, thus it may be converted to the high precision fraction representation.

Complex types (including bitmap) have associated element names that are used to delimit the value. This simplifies parsing by ensuring that the more complex parsing tasks are associated with unique element tags.

![back to top](images/top.gif) Back to top

 Back to top

## boolean

```
boolean
<!entity % boolean "#pcdata" -- or nmtoken in an attribute -- >
```
A boolean value is represented as a keyword indicating the state of the flag. The following keywords are defined.

| Value for true | Value for false | 
|---|---|
| true | false | 
| yes | no | 
| on | off | 
| t | f | 
| 1 | 0 | 

An implementation may write any value and must recognize all values. An implementation is free to change values from one representation to another.

![back to top](images/top.gif) Back to top

 Back to top

## fraction

```
fraction
<!entity % fraction "#pcdata" -- or nmtoken in an attribute -- >
```
All numeric values (i.e., values of dimensionless quantities) within this proposal can be stored as integers by scaling them by 2 6 (65536). A number may be given either in this form, with the suffix f or as a decimal number with no suffix. Thus, the following hypothetical elements represent the same value.

```
<fillwidth>0.25</fillwidth>
<fillwidth>16384f</fillwidth>
```
A quantity with the f suffix must be a whole number; fractional numbers are not permitted. The resultant integer must be representable as a 32-bit 2's complement signed number; thus, the effective range of the representation is 32768 (in fact, less than 32768 and greater than or equal to -32768.)

A conforming implementation is required to preserve values that are expressed as f values. Values represented as decimal numbers may be converted to an f value and stored that way. An application is permitted to record internally generated values in any appropriate unit; however, a value read in from an existing document must either be maintained to the full original precision or must be converted into an f value.

If the implementation is unable to do this, it must warn the user that data may be lost. (It is acceptable to issue such a warning once when externally generated data is first encountered.)

When a decimal value is converted into f format, the implementation may use any arithmetic rounding mode; however, a whole number must be converted to the f format exactly. It is recommended that implementations convert by rounding to minus infinity and that the convertion always be exact.

![back to top](images/top.gif) Back to top

 Back to top

## ordinate

```
ordinate
<!entity % ordinate "#pcdata" -- or nmtoken in an attribute -- >
```
The units of the coordinate system established by coord are of some nominal type, which is referred to as ordinate. This is a measure of length, but it is only used in relation to the rectangle that coord establishes. Any value of type ordinate will be scaled by the *w* and *h* values of the coord and the resulting ratio used to establish a real measurement on the output device.

A conforming implementation must be able to handle ordinate values of up to 30 bits plus sign (i.e., a 31-bit signed integer, not a 32-bit signed integer). It is recommended, however, that implementations attempt to produce coordinates for path and similar elements that have about 16 bits of precision. This will minimize the chance of either underflow or overflow in a non-conforming implementation.

ordinate values are always integral. A decimal point may not appear in a value of type ordinate. No unit specifiers may be appended to values of type ordinate.

![back to top](images/top.gif) Back to top

 Back to top

## length

```
length
<!entity % length "#pcdata" -- or nmtoken in an attribute -- >
```
A length is a real-world measurement or, sometimes, a measurement in device pixels. It is recommended that implementations avoid the use of device pixels (px).

All the standard [CSS1](https://www.w3.org/pub/WWW/TR/REC-CSS1) unit qualifiers are permitted on a length. In addition, the qualifier emu may be used. This qualifier refers to a unit -- the EMU (English Metric Unit) -- which is a common denominator of the measurement quantities in widespread use in computer graphics. The EMU is inch / 914400, i.e., there are 914400 EMU per inch. The following table lists the number of EMUs in a small number of commonly encountered units.

| Number of EMUs | Number per Inch | Number per Millimeter | Description | 
|---|---|---|---|
| 360 | 0.01 | Win32 HIMETRIC | |
| 12700 | 72 | "point" | |
| 635 | 1440 | Win32 TWIP | |
| 762 | 1200 | High-resolution printer | 

Fractional numbers of EMUs are not permitted. Any measurement must be representable as a 32-bit signed integral number of EMUs -- this limits the magnitude of a measurement to 2348 inches -- about 59 meters or 65 yards. Because the measurements always refer to the size of a rendering on a nominally screen- or page-sized output device, they will always be within this range.

Notice, however, that the representation is inappropriate for real-world measurements and that where these are recorded (for example, to record the real-world size of a path) some other representation must be used.

A conforming implementation is required to preserve values that are exact numbers of EMUs. Values represented in any other way may be converted to an EMU value and stored that way. An application is permitted to record internally generated values in any appropriate unit; however, a value read in from an existing document must either be maintained to the full original precision or must be converted into an EMU value.

If the implementation is unable to do this, it must warn the user that data may be lost. (It is acceptable to issue such a warning once when externally generated data is first encountered.)

In practice, physical lengths are used for relatively few measurements in this proposal. The data which is normally most important is the path data and this is encoded in the coordinate system defined, on a per-shape basis, by coord.

### Alternative representations

The standard length representations of HTML are defined by [CSS1](https://www.w3.org/pub/WWW/TR/REC-CSS1#length-units) . Relative units, with the exception of the pixel, are not meaningful in the context within which lengths are used in this proposal and must not be used. If the document records the intended (target) pixel size, this defines the translation of pixels into EMU; otherwise, the default of 90 dpi defined by [CSS1](https://www.w3.org/pub/WWW/TR/REC-CSS1#length-units) should be used.

With the exception of emu, any value may be given as a decimal fraction. When a decimal value is converted to EMU, the implementation may use any arithmetic rounding mode. (The only way for an authoring application to guarantee a particular result is to specify it in emu.)

If no unit specifier is given in a length value, the implementation must assume emu.

![back to top](images/top.gif) Back to top

 Back to top

## measure

```
measure
<!entity % measure "#pcdata" -- or nmtoken in an attribute -- >
```
A measure is a quantity that may be either a [length](basic-vml-types.html#length) or a [fraction](basic-vml-types.html#fraction). This closely resembles the HTML and CSS length measurements, which can, in many cases, either be physical measurements or percentages of some other quantity. If no unit specifier is given, the value must be assumed to be a decimal fraction (thus, this behavior is inherited from fraction, not from length.)

Unlike length, a pixel value has a context-defined meaning, so conversion to emu is normally inappropriate. There are three possible fundamental representations that the implementation must maintain (i.e., one representation cannot be converted into another without loss of information).

- A fractional value should be maintained in the [fraction](basic-vml-types.html#fraction)format (an " f " value).
- A physical length should be maintained in EMU.
- A pixel value should be maintained as a whole number of pixels.

Fractional numbers of pixels are not permitted.

### Alternative representations

All the alternate representations of both [fraction](basic-vml-types.html#fraction) and [length](basic-vml-types.html#length) are permitted.

![back to top](images/top.gif) Back to top

 Back to top

## angle

```
angle
<!entity % angle "#pcdata" -- or nmtoken in an attribute -- >
```
The fundamental representation of an angle is a number of degrees multipled by 2 6 (65536) and stored as an integer. Because the coordinate space is inverted (positive y axis is down), a clockwise angle is positive. A conforming implementation is required to preserve the full precision of such a value.

An implementation is permitted to use any range for angles and is permitted to normalise an angle (for example to -180 to +180 or 0 to 360 ). Implementations are not required to be consistent; however, the integral representation of an angle must not exceed the range of a 32-bit signed integer.

The suffix fd is used to identify this representation of an angle (fractional degree). Notice that this is distinguished from the f suffix for a dimensionless fraction although identical arithmetic can be used to support it. The default for an angular value is simple degrees, i.e., an unscaled value. This may also be signalled with the suffix " " (the degree symbol); however, use of this depends on having a suitable document encoding -- consequently, the suffix deg is also defined to mean degrees. The full set of possible suffices are as follows.

| Suffix | Conversion Factor | Comments | 
|---|---|---|
| fd | 1 | High-precision internal representation | 
| none, deg, | 65536 | Degrees | 
| rad | 65536pi/180 | Radians | 

### Alternative representations

The scaling transformation has discontinuities at odd multiples of 45 . It is, therefore, extremely important for the conversion of any inexact quantity to be well defined. For this reason, the arithmetic of conversion is defined to round towards minus infinity.

Because this may be difficult or impossible to guarantee in some implementations, the use of the following is defined to be a level 3 feature:

- Any fractional degree value.
- Any radian value

Thus, values qualified fd and unqualified integral values, or integral values qualified deg or must be handled exactly by a conforming level 0 implementation; other values need not. It is strongly recommended that any implementation handle the conversion from a fractional degree value to a scaled (fd) degree value exactly. This can be done without floating point support.

The more exacting requirements for conversion distinguish fd from f.

![back to top](images/top.gif) Back to top

 Back to top

## color

```
c
<!element c  %color;>
```
Colors are an essential part of modern computer graphics. The proposal uses the established methods of specifying fixed colors. However, colors in diagrams are rarely simple static colors; they are often derived from other elements in the diagram. Much of this information is very application-specific, so this proposal provides two very basic mechanisms to specify such behavior:

- A color may be derived from another color in the same shape.
- A small number of arithmetic operations are defined for deriving, or modifying, a color.

The prototype shape mechanism supplements this by allow prototypes to be defined from which colors can be inherited.

```
color
<!entity % color "( %color-unit; | pure | %color.adjustment; )*">
```
A color value is a superset of the [CSS1 color definition](https://www.w3.org/pub/WWW/TR/REC-CSS1#color-units) . The extensions allow the RGB color value to be determined from other colors within the shape or from an overall color scheme defined using CSS1.

If the value of an element is defined to be a color, the *content* of an element defines the color value by means of a single color token optionally modified by an arithmetic operation on the corresponding RGB color.

![back to top](images/top.gif) Back to top

 Back to top

### Color units

The full set of color tokens come from a variety of sources: HTML, CSS1, and this proposal. They are defined as follows using notation from [CSS1](https://www.w3.org/pub/WWW/TR/REC-CSS1) or the XPointer notation defined for XML linking.

In the XPointer definitions, the location source is the element containing the color value, and the expression refers to the whole element set of the shape as though any base prototype elements had been merged with the shape. When the corresponding element does not exist, the default value for that element is used in its place.

| Color | Definition | Level | Description | 
|---|---|---|---|
| name | See below | 0 | HTML color name, as listed in the table below. | 
| #rr'gg'bb' | #rr'gg'bb' | 0 | Standard CSS1/sRGB color representation using values in the range 0..255 represented using 2 hexadecimal digits each. | 
| #rgb | #rrggbb | 1 | Shortened CSS1 form with only three hexadecimal digits. | 
| rgb(r,g,b) | #(r)(g)(b) | 1 | CSS1 rgb form; the elements of the rgb value are converted as defined in [CSS1](https://www.w3.org/pub/WWW/TR/REC-CSS1#color-units). | 
| fill | ancestor(1,shape) child(1, fill) child(1, color) | 1 | The foreground fill color of the shape. | 
| fillBack | ancestor(1,shape) child(1, fill) child(1, back) child(1, color) | 1 | The background color of the shape fill. | 
| line | ancestor(1,shape) child(1, line) child(1, color) | 1 | The foreground line color of the shape. | 
| lineBack | ancestor(1,shape) child(1, line) child(1,back) child(1, color) | 1 | The background line color of the shape. | 
| lineOrFill | line, fill | 1 | The line value if not defaulted, otherwise the fill value. This effectively returns the color that is at the edge of the shape. | 
| fillThenLine | fill, line | 1 | The fill value if not defaulted, otherwise the line value. This effectively returns the main shape color (if the shape is unfilled, the result will be the line color). | 
| shadow | ancestor(1,shape) child(1, shadow) child(1, color) | 2 | The color of the shadow (this is a level 2 feature). | 
| scheme | See below | 1 | A scheme color from the scheme defined for the document; see below. | 
| scheme( index) | See below | 1 | Scheme color index, starting from 0; see below. | 
| this | Implied | 2 | The operation (filling a path, or drawing it) is defined in some other way (for example, as a bitmap), and the color specifies a "modification" to the colors so implied. | 
| palette( index) | Implied | 3 | Behaves in the same way as this, except that exactly one entry in a bitmap color table is identified. Permitted only where explicitly stated. | 
| none | - | 2 | Indicates the absence of a color; may be used to cancel a drawing operation that uses the color. | 
| system | See below | 3 | A color defined by the system user interface. | 

This color allows a color value to specify a modification to a color which is derived in some other way; in particular, a single operation may be specified for all the colors in a bitmap. The palette(*index*) color identifies a particular entry in a palette-mapped bitmap. Use of this is only defined for recording a color table entry that should be regarded as transparent in such a bitmap.

The definition of a color value must not refer to itself, either directly or indirectly. If such a definition is encountered, it is recommended, but not required, that the implementation treat the undefined value as black.

![back to top](images/top.gif) Back to top

 Back to top

### HTML colors

[HTML](https://www.w3.org/TR/WD-html40-970708/types.html#h-6.3) defines the following sixteen color names:

Color names and sRGB values

![Example of black color.](images/black.gif)

Black = "#000000"

![Example of green color.](images/green.gif)

Green = "#008000"

![Example of silver color.](images/silver.gif)

Silver = "#C0C0C0"

![Example of lime color.](images/lime.gif)

Lime = "#00FF00"

![Example of gray color.](images/gray.gif)

Gray = "#808080"

![Example of olive color.](images/olive.gif)

Olive = "#808000"

![Example of white color.](images/white.gif)

White = "#FFFFFF"

![Example of ywllow color.](images/yellow.gif)

Yellow = "#FFFF00"

![Example of maroon color.](images/maroon.gif)

Maroon = "#800000"

![Example of navy color.](images/navy.gif)

Navy = "#000080"

![Example of red color.](images/red.gif)

Red = "#FF0000"

![Example of blue color.](images/blue.gif)

Blue = "#0000FF"

![Example of purple color.](images/purple.gif)

Purple = "#800080"

![Example of teal color.](images/teal.gif)

Teal = "#008080"

![Example of fuchsia color.](images/fuchsia.gif)

Fuchsia = "#FF00FF"

![Example of aqua color.](images/aqua.gif)

Aqua = "#00FFFF"

![back to top](images/top.gif) Back to top

 Back to top

### Scheme colors

The scheme colors referenced by scheme are defined at the document level using the meta tag with a name attribute of "Theme Color Scheme".

```
<meta name="Theme Color Scheme"
  content="rrggbb, rrggbb, rrggbb, rrggbb, rrggbb, rrggbb, rrggbb, rrggbb">
```
This tag allows up to eight scheme colors to be defined. Undefined colors should default to black. The scheme colors allow the color scheme used for a complete document to be changed just by altering the Theme Color Scheme contents. To ensure that graphics imported from different authoring applications make consistent use of the scheme colors, the following interpretations are defined. The "usage" is a short description of the purpose, and the "description" column provides additional details.

| Index | Name | Usage | Description | 
|---|---|---|---|
| 0 | scheme.background | Background | The color used for the background of a graphic (and, frequently, for the whole page). | 
| 1 | scheme.text | Text and lines | The color for text attached to a shape and the standard line color. | 
| 2 | scheme.shadow | Shadows | Standard shadow color -- the color typically used for shape shadows. | 
| 3 | scheme.title | Title text | The color to use for heading or title text. | 
| 4 | scheme.fill | Fills | Standard fill color -- the color typically used to fill shapes. | 
| 5 | scheme.accent | Accent | Normal "highlight" color used to emphasis an important element of a graphic. | 
| 6 | scheme.hyperlink | Accent and hyperlink | Highlight color used for hyperlinks. May be used for other purposes where the color denotes a link to other information. | 
| 7 | scheme.followed | Accent and followed hyperlink | Highlight color for followed hyperlinks; also appropriate for "backwards" links. | 

A scheme color may be referred to either by name or by index, thus scheme.fill and scheme(4) are the same color.

Scheme colors do not participate in the defaulting scheme if a color is not specified. An unspecified fill color must always be interpreted as white, regardless of the color of scheme color 4. The "accent" colors should contrast with both the background (0) and the fill (4) colors, and text and title text colors should have the same property. One standard technique is to make the accents colored and the standard text uncolored (typically black or white).

![back to top](images/top.gif) Back to top

 Back to top

### System colors

Applications sometimes record colors based on operating system settings within graphics. Normally these are transient and need not be written out; thesystemcolor definitions exist solely to support this. A system color is introduced by defining an appropriate tag in a new namespace and inserting the appropriate information in the element content.

This proposal defines such a tag to encode the Windows user interface colors defined in the winuser.h header file.

```
win.color
<!element win.color #pcdata>
```
The content of the element is a single integer which contains the value of the relevant COLOR_ define from winuser.h. A similar technique can be adopted for any system- or application-specific color specification. It is strongly recommended that this feature be used only for backward compatibility.

![back to top](images/top.gif) Back to top

 Back to top

### Pure colors

```
pure
<!elementpure empty>
```
If the element <pure/> appears in a color value, it is a hint that the color should not be approximated by a dither pattern. This is a level 1 feature, and a conforming implementation need not honor it. The designation is important for graphics displayed on medium-resolution devices, such as video displays, where small features (such as lines) may cause bad aliasing with dithered colors. On devices such as printers, which normally dither all colors except for the few fully saturated colors, the dithering is normally sufficiently fine to avoid this problem.

![back to top](images/top.gif) Back to top

 Back to top

### Color adjustments

The base color may be adjusted by arithmetic operations on the RGB value. These operations are defined using additional elements within the color value. Such adjustments are useful only when applied to colors derived from other elements. It is valid to specify such an adjustment on a fixed color value; however, an implementation is permitted to reduce this to the corresponding RGB value and store that instead of the original.

All the color adjustment features described in this section are level 1 features.

```
color.adjustment
<!entity % color.adjustment  -- change to make to a color --
  "( %color.op; )?, ( %color.adj; )*"
>
color.op
<!entity % color.op          -- arithmetic operation --
  "( darken | lighten | add | subtract | reverseSubtract |
  blackWhite )"
>
<!element   darken           %color.parameter;>
<!element   lighten          %color.parameter;>
<!element   add              %color.parameter;>
<!element   subtract         %color.parameter;>
<!element   reversesubtract  %color.parameter;>
<!element   blackwhite       %color.parameter;>
color.parameter
<!entity % color.parameter  "#pcdata" >
color.adj
<!entity % color.adj          -- additional adjustment to color --
  "invert | invert128 | gray"
>
<!element   invert       empty>
<!element   INVERT128    empty>
<!element   gray         empty>
```
The parameter of the first six operations is a single integral numeric value in the range 0 to 255. The adjustment is performed on the 3x8bit RGB value as follows:

- If <gray/> is specified, the RGB value is replaced by yyy, where y is the luminance (y') value calculated from the sRGB value in following the ITU-r BT.709. This calculation is: - `y = 0 2125xr + 0 7154xg + 0 0721xb`
- If a color.op modification is given, each component is separately adjusted according to the table below. c is the component value, and p is the color.parameter value. - Operation - Formula - darken - c := cxp/255 - lighten - c := 255 - (255-c)xp/255 - add - c := c + p - subtract - c := c - p - reversesubtract - c := p - c - blackwhite - if c < p thenc := 0elsec := 255 - In each case, if the calculated component value, c, exceeds 255, then 255 is used, and if it is less than 0, then 0 is used. 
- If <INVERT128/> is given, the value 128 is subtracted or added to each component according to whether the component is less than 128 or not. - `if c < 128 then c := c + 128 else c := c - 128`
- If <invert/> is given, each component is replaced by 255 minus the value of the component. - `c := 255-c`

![back to top](images/top.gif) Back to top

 Back to top

## font

```
font
<!element font any>
<!attlist font 
   style     cdata  #implied>
```
A font is identified using a style attribute as defined in [CSS1 section 5.2 (font properties)](https://www.w3.org/pub/WWW/TR/REC-CSS1#font-properties) . The body of the font element is, at present, undefined but may be used in the future to encode standard font information. Initial implementations of this proposal should preserve but not interpret the information.

It is conceivable that support will be added in the future for out-of-line font information (downloadable fonts, or shared font resources). This will be done by an XML-link element within the content of the font element, ensuring backward compatbility with initial implementations.

![back to top](images/top.gif) Back to top

 Back to top

## bitmap

```
bitmap
<!element   bitmap   empty>
<!attlist   bitmap
   XML-link    cdata               #fixed "simple"
   href        cdata               #REQUIRED
   title       cdata               #implied
   behavior    cdata               #implied
   show        (embed|replace|new) #fixed "embed"
   inline      (true|false)        #fixed "true"
   actuate     (auto|user)         #fixed "auto"
>
```
The bitmap element allows a reference to an out-of-line picture resource (normally a bitmap) to be included in a graphic.

bitmap is a level 1 feature.

The behavior attribute may be used to indicate how the bitmap should be handled by an editing application. The value may be one or both of the following tokens.

| Token | Description | 
|---|---|
| separate | Marks the bitmap as a separate entity, which should not be regarded as an integral part of the document. The bitmap should not be kept with the document. If the document is copied, the bitmap should not be copied; if the document is moved, the bitmap should not be moved with it. | 
| original | The title attribute identifies the original location of the bitmap as a URL; otherwise, the meaning of title is not specified. | 

These values are both hints as to the expected behavior. The separate option refers to the behavior of the data referred to by href. If both separate and original are given, the application is expected to disregard the href URI and regenerate the bitmap from the original data. If only original is given, the application is expected to use the href URI to find the bitmap but may give the user the option of regenerating it.

It is valid to make the href URI and the title attribute the same (lexical) value -- this is appropriate if the referenced bitmap is not "stored with" the document. It is intended (though not required) that href be used for the document's own copy of the bitmap -- which may be deleted if the referencing shapes are deleted -- and that title be used to indicate a shared copy. Thus, if both contain the same value there is no document-specific copy.

Applications may disregard the hint if it does not fit in with the actual storage model of the XML data.

![back to top](images/top.gif) Back to top

 Back to top

### Picture file formats

Within the context of this proposal, external data is invariably either a bitmap or a file which is used to produce a bitmap. At render level 0, no external bitmap format need be supported -- paths may only be filled with solid colors. To render the full set of render level 1 fills, bitmaps need to be supported. Render level 1 includes (only) the following formats:

- JFIF, i.e. ISO/IEC 10918 format data embedded within a file with the JFIF header (which may be regarded as a particular APP0 marker after the SOI maker) and including (only) the range of JPEG formats supported by the IJG v6 code.
- PNG, as defined by the PNG version 1.0 specification.

Render level 2 also includes support for the following:

- GIF, as defined by the GIF specification published by CompuServ in 1987 (normally referred to as "GIF87a"). GIF89a must also be supported at this level, subject to the restriction that the data must not contain any extension blocks that need interpretation to display the bitmap other than graphics control extensionswithouta requirement for user input or a delay time. This allows comments to be included, but not the plain text extension. An application may insert application (0x21, 0xFF) extensions but, using the terminology of this proposal, these must contain only editing, not rendering, data.

Any other data format used in the graphic forces that graphic to be at least editing level 3 and possibly rendering level 3 (if the data is necessary to render the graphic). An application is encouraged to publish the formats which it supports. For example, Microsoft Office supports the following additional formats natively and may therefore write editing data in this form:

- WMF -- Windows metafile (Win 3.1 format)
- EMF -- Windows "enhanced" metafile (Win32 format)
- PICT -- Mac OS QuickDraw PICT file (all versions but with no QuickTime records or other extensions)
- BMP -- Windows bitmap file format, "os/2" (BITMAPCORE), BITMAPINFO, BITMAPV4, and BITMAPV5 formats

![back to top](images/top.gif) Back to top

 Back to top

## vector

```
v
<!element v "( #pcdata | p )*">
```
A vector graphic path is encoded as pcdata. The content of the v element is mixed, containing a vector path description optionally parameterized with p elements.

---

## vml data types
`vml-data-types.md`

					

					

[Bazı bilgiler, ticari olarak piyasaya sürülmeden önce önemli ölçüde değiştirilebilen önceden yayımlanmış ürünle ilgilidir. Microsoft, burada sağlanan bilgilerle ilgili olarak açık veya zımni hiçbir garanti vermez.]

Bu bölümde VML veri türleri açıklanmaktadır.

## Bu bölümde

- 
              [IVgAdjustments Veri Türü](msdn-online-vml-ivgadjustments-data-type.html)
- 
              [IVgColor](msdn-online-vml-ivgcolor.html)
- 
              [IVgPoints Veri Türü](msdn-online-vml-ivgpoints-data-type.html)
- 
              [IVgVector2D Veri Türü](msdn-online-vml-ivgvector2d-data-type.html)
- 
              [VgAngleInDegrees Veri Türü](msdn-online-vml-vgangleindegrees-data-type.html)
- 
              [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html)
- 
              [VgFraction Veri Türü](msdn-online-vml-vgfraction-data-type.html)
- 
              [VGLength](msdn-online-vml-vglength.html)
- 
              [VgTriState](msdn-online-vml-vgtristate.html)

---

## web workshop ::  specs ::  standards ::  :: how to use vml on web pages
`web-workshop---specs---standards----how-to-use-vml-on-web-pages.md`

					

					

Bu belge, World Wide Web Konsorsiyumu'na (W3C) gönderilen [Vektör İşaretlemesi Dili (VML) belirtimini](https://www.w3.org/TR/NOTE-datetime.html) tamamlar. Bu belge ve tam VML belirtimi ile web sayfaları tasarlamak için VML'yi kullanabilmeniz gerekir. HTML hakkında zaten bir bilgiye sahip olduğunuzu varsaydık.

## Bölüm I: Temel Konular

- 
              [Temel Şekiller Çizimi](web-workshop---how-to-use-vml-on-web-pages----drawing-basic-shapes.html)
- 
              [Önceden Tanımlanmış Şekilleri Kullanma](web-workshop---how-to-use-vml-on-web-pages----using-predefined-shapes.html)
- 
              [Boyama Şekilleri](web-workshop---how-to-use-vml-on-web-pages----coloring-shapes.html)
- Şekilleri Ölçeklendirme 
- Şekilleri Konumlandırma 
- 
              [Şekilleri Gruplandırma](web-workshop---how-to-use-vml-on-web-pages----grouping-shapes.html)

## Bölüm II: Gelişmiş Konular

- Shapetype Öğesini Kullanma 
- 
              [Vuruş Öğesi](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html)Kullanma
- 
              [Dolgu Öğesini Kullanma](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html)
- 
              [Görüntü Öğesini Kullanma](web-workshop---how-to-use-vml-on-web-pages-----image--element.html)
- 
              [Arka Plan Öğesi](web-workshop---how-to-use-vml-on-web-pages-----background--element.html)Kullanarak
- 
              [Gölge Öğeyi Kullanma](web-workshop---how-to-use-vml-on-web-pages-----shadow--element.html)
- 
              [Yol Öğesini Kullanma](web-workshop---how-to-use-vml-on-web-pages-----path--element.html)
- 
              [Textbox Öğesini Kullanma](web-workshop---how-to-use-vml-on-web-pages-----textbox--element.html)
- 
              [Yerel Koordinat Alanı Kullanarak](web-workshop---how-to-use-vml-on-web-pages----local-coordinate-space.html)
- 
              [Formül Öğesini Kullanma](web-workshop---how-to-use-vml-on-web-pages-----formulas--element.html)
- handles öğesini [kullanarak](web-workshop---how-to-use-vml-on-web-pages-----handles--element.html)
- Textpath Öğesi [Kullanarak](web-workshop---how-to-use-vml-on-web-pages-----textpath--element.html)

Bu başvuruda sağlanan örnekler Internet Explorer için tasarlanmıştır. Mümkün olduğunda çizimler de sağladık.

---

## web workshop ::  how to use vml on web pages ::  :: drawing basic shapes
`web-workshop---how-to-use-vml-on-web-pages----drawing-basic-shapes.md`

					

					

Bu konu başlığında, VML kullanarak şekil çizmenin ne kadar kolay olduğunu göstereceğiz.

Aşağıdaki resimde gösterildiği gibi Web sayfasında kırmızı oval oluşturmak için, grafik düzenleme aracını kullanarak ovali çizebilir, çiziminizi bit eşlem olarak kaydedebilir ve ardından bit eşlemi Web sayfanıza ekleyebilirsiniz:

              ![oval1.gif (627 bayt)](images/oval1.gif) 

              

Alternatif olarak, grafik çizmek için VML kullanabilirsiniz. Yukarıdaki örnekte, web sayfanızın `<BODY>` bölgesine aşağıdaki satırları yazarak kırmızı ovali çizebilirsiniz:

```
<v:oval style='width:100pt;height:75pt' fillcolor="red"> </v:oval>
```
              `<v:...>` ve `</v:...>`, [XML söz diziminde](web-workshop---how-to-use-vml-on-web-pages----drawing-basic-shapes.html#xml-structure)başlangıç etiketi ve bitiş etiketidir.
              `style='width:100pt; height:75pt'`
              [
              ](web-workshop---how-to-use-vml-on-web-pages----drawing-basic-shapes.html#css-information)CSS bilgileri sağlar. 
              **oval** ve **dolgu rengi**="kırmızı" [VML öğeleri](web-workshop---how-to-use-vml-on-web-pages----drawing-basic-shapes.html#vml-elements).

VML'de özellik özniteliklerini değiştirerek grafikleri değiştirebilirsiniz. Yukarıdaki örnekte, aşağıdaki VML gösteriminde gösterildiği gibi `fillcolor="red"``fillcolor="blue"`olarak değiştirirseniz, kırmızı oval maviye dönüşür:

```
<v:oval style='width:100pt;height:75pt' fillcolor="blue"> </v:oval>
```
VML'yi destekleyen tarayıcılar, ayrı görüntü dosyalarını indirmek zorunda kalmadan VML'de temsil edilen grafikleri işleyebilir ve görüntüleyebilir. VML'de temsil edilen grafiklerin çoğu tarayıcılarda daha hızlı işlenir ve daha az disk alanı ve indirme süresi gerektirir.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## XML Yapısı

VML, Genişletilebilir Biçimlendirme Dili (XML) kurallarına göre biçimlendirilir. Herhangi bir standart XML ayrıştırıcısı VML'yi ayrıştırabilir ve sonuçta elde edilen verileri VML'ye özgü bir işlemciye verebilir. Tarayıcılara VML'ye özgü bir işlemciye veri aktarmayı bildirmek için, [ ad alanları ve ](web-workshop---how-to-use-vml-on-web-pages----appendix.html)[eklenmiş özel nesneler](web-workshop---how-to-use-vml-on-web-pages----appendix.html)gibi bazı bilgileri yazmanız gerekir. Daha sonra VML kullanarak önceki örnekte yaptığınız gibi `<BODY>` bölgesine grafik yazabilirsiniz.

Her XML etiketindeki `"v:"` ön eki, etiketi VML olarak tanımlar. 
              `<BODY>` bölgesindeki `"v:"` öneki `<html xmlns:v="...">`ile tutarlı olmalıdır.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## CSS Bilgileri

VML, grafiklerin boyutunu belirlemek ve grafikleri Web sayfasına konumlandırmak için [Basamaklı Stil Sayfaları, Düzey 2 (CSS2)](https://www.w3.org/TR/PR-CSS2/) kullanır. Yukarıdaki örnekte ovalin boyutunu 100 punta (genişlik) 75 punta (yükseklik) (`style='width:100pt;height:75pt'`) olarak belirttik.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## VML Öğeleri

Yukarıdaki örnekte, oval çizmek için önceden tanımlanmış bir VML `<oval>` öğesi kullandık. Daha sonra ovali kırmızıyla doldurmak için `<oval>` öğesinin **fillcolor** özellik özniteliğini kullandık.

              [XML 1.0 belirtiminin](https://www.w3.org/TR/REC-xml)[Başlangıç Etiketleri, Bitiş Etiketleri ve Empty-Element Etiketleri](https://www.w3.org/TR/REC-xml#sec-starttags) bölümüne bağlı olarak, içeriği olmayan herhangi bir öğe için boş öğe etiketleri kullanılabilir. Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi, `<oval>` öğesinde içerik (alt öğe) yoktur. (**stilinin** ve **dolgu rengi**`<oval>` öğesinin öznitelikleri olduğunu unutmayın; bunlar alt öğe değildir.)

```
<v:oval style='width:100pt;height:75pt' fillcolor="red"> </v:oval>
```
Bu nedenle, yukarıdaki satırla aynı şeyi temsil etmek için aşağıdaki VML gösteriminde gösterildiği gibi empty-element etiketini kullanabilirsiniz.

```
<v:oval style='width:100pt;height:75pt' fillcolor="red" />
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Özet

VmL kullanarak bir Web sayfasına grafik çizebilir ve ardından yalnızca özellik özniteliklerini değiştirerek bu grafikleri özelleştirebilirsiniz. Ayrıca, VML'de temsil edilen grafiklerin çoğu tarayıcılarda daha hızlı işlenir ve daha az indirme süresi ve disk alanı alır.

---

## web workshop ::  how to use vml on web pages ::  :: positioning shapes
`web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.md`

					

					

VML kullanarak Bir Web sayfasında şekil çizmeyi ve renklendirmeyi öğrendinsiniz. Bu konu başlığında, grafikleri bir Web sayfasına tam olarak konumlandırmak için VML kullanacaksınız.

VML, şekilleri Web sayfasına konumlandırmak için [CSS2](https://www.w3.org/TR/PR-CSS2/)[Box Model](https://www.w3.org/TR/CSS2/box.html) ve [Görsel İşleme Modeli](https://www.w3.org/TR/CSS2/visuren.html) bölümlerinde tanımlanan söz dizimini kullanır. Temel noktanın Web sayfasında nerede bulunduğunu belirlemek için [statik](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#static), göreli [veya mutlak ](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#relative)[ kullanabilirsiniz. Ardından ](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#absolute)**üst** ve **sol** stili özniteliklerini kullanarak şeklin içeren kutusunun konumlandırılacağı temel noktadan uzaklığı belirtebilirsiniz.

Web sayfasındaki şekillerin z sırasını belirtmek için [z dizini](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#z-index) de kullanabilirsiniz.

Ayrıca VML, şekilleri döndürmek veya çevirmek için [döndürme](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#rotation) ve [çevirme](web-workshop---how-to-use-vml-on-web-pages----positioning-shapes.html#flip) sağlar.

Bu konuda:

## statik

Varsayılan konum stili statiktir ve bu, tarayıcılara şekli metin akışındaki geçerli konumuna (temel nokta) yerleştirmelerini ve **üst** ve **sol** stil özniteliklerindeki ayarları yoksaymalarını bildirir.

Örneğin, aşağıdaki VML gösteriminde, kırmızı oval aşağıdaki resimde gösterildiği gibi "Şeklin başlangıcı:" metninin hemen arkasına yerleştirilir:

              ![shape1-ps.gif (2123 bayt)](images/shape1-ps.gif) 

              

```
<body>
Beginning of the shape:
<v:oval style='width:80pt;height:90pt' fillcolor="red" />
End.
</body>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## akraba

Konum stili özniteliğini "göreli" olarak ayarlamak, metin akışındaki geçerli noktadan (temel nokta) uzaklık içeren bir kutu yerleştirmenize olanak tanır. Uzaklık, **üstten** ve **soldan** stil özniteliklerindeki ayarlar tarafından belirlenir. Göreli olarak konumlandırılan içeren kutunun metin akışında yer kapladığını unutmayın.

Örneğin, aşağıdaki VML gösteriminde kırmızı oval, aşağıdaki resimde gösterildiği gibi soldan 20 nokta ve metin akışındaki geçerli noktaya göre en üstten 10 nokta konumlandırılır:

              ![shape3.gif (2048 bayt)](images/shape3.gif) 

              

```
<body>
Beginning of the shape:
<v:oval style='position:relative;left:20pt;top:10pt;width:80pt;
height:90pt;' fillcolor="red" />
End.
</body>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## mutlak

Konum stili özniteliğini "mutlak" olarak ayarlamak, içeren kutunun, şekli içeren konumlanmış ebeveyn öğesinin sol üst köşesinden (temel nokta) belirli bir mesafeye tam olarak yerleştirilmesine olanak tanır. Yerleşimi mutlak olan içerici kutunun metin akışında yer kaplamadığını unutmayın.

Örneğin, aşağıdaki VML gösteriminde, kırmızı oval `<body>` öğesinde (Web sayfasının tamamı) bulunur; bu nedenle, temel nokta Web sayfasının sol üst köşesindedir. Ovalli içeren kutu, aşağıdaki resimde gösterildiği gibi, Web sayfasının sol üst köşesine göre, soldan tam olarak 20 nokta ve üstten 10 nokta olarak konumlandırılmıştır.

              ![shape2.gif (2006 bayt)](images/shape2.gif) 

              

```
<body>
Beginning of the shape:
<v:oval style='position:relative;left:20pt;top:10pt
width:80pt; height:90pt;' fillcolor="red" />
End.
</body>
```
              ![Başa Dön](images/top.gif) Başa Dön

               Başa Dön

## katman dizilimi

Başka bir şekille çakışan bir şekli konumlandırmak mümkündür. Normalde, HTML kodunda en son listelenen grafik en üstte görünür.

VML'de, **z-index** stil özniteliğini kullanarak z sırasını denetleyebilirsiniz. Bu özniteliğin değeri sıfır, pozitif bir tamsayı veya negatif tamsayı olabilir. Daha büyük bir z dizini değerine sahip grafik, daha küçük bir z dizini değerine sahip grafiğin üzerinde görüntülenir. Her iki grafik de aynı z dizini değerine sahip olduğunda, HTML kodunda en son listelenen grafik en üstte görünür.

Örneğin, aşağıdaki VML gösteriminde mavi dikdörtgenin üzerinde kırmızı oval görüntülenir. Bunun nedeni, kırmızı ovalin z dizini değerinin mavi dikdörtgenin z dizini değerinden büyük olmasıdır.

              ![shape4.gif (572 bayt)](images/shape4.gif) 

              

```
<v:oval
style='position:relative;left:10pt;top:20pt;width:100pt; height:80pt;z-index: 1'
fillcolor="red" />
<v:rect style='position:relative;left:10pt;top:45pt;width:100pt; height:80pt; z-index:0' fillcolor="blue" />
```
Aşağıdaki VML gösteriminde gösterildiği gibi z dizinini değiştirirseniz, kırmızı oval mavi dikdörtgenin arkasına taşınır.

              ![shape5.gif (469 bayt)](images/shape5.gif) 

              

```
<v:oval
style='position:relative;left:10pt;top:20pt;width:100pt; height:80pt;z-index:0'
fillcolor="red" />
<v:rect style='position:relative;left:10pt;top:45pt;width:100pt; height:80pt;z-index:1'
fillcolor="blue" />
```
Negatif bir tamsayı sağlarsanız, aşağıdaki VML gösteriminde gösterildiği gibi grafikleri normal metin akışının arkasına konumlandırmak için z-index kullanabilirsiniz.

              ![shape6.gif (2125 bayt)](images/shape6.gif) 

              

```
<body>
Beginning of the shape:
<v:oval style='position:relative;left:20pt;top:10pt;z-index:-1;
width:80pt;height:90pt;' fillcolor="red" />
End.
</body>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## rotasyon

Şeklin eksenini kaç derece açmasını istediğinizi belirtmek için **döndürme** stil özniteliğini kullanabilirsiniz. Pozitif değer saat yönünde döndürmeyi gösterir; negatif bir değer saat yönünün tersine döndürmeyi gösterir.

Örneğin, '= '... rotation:90' stili' belirtirseniz, şekli saat yönünde 90 derece döndürebilirsiniz.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## çevir

Şekli x veya y ekseninde aşağıdaki tabloya göre çevirmek için **flip** stili özniteliğini kullanabilirsiniz:

| Değer | Açıklama | 
|---|---|
| x | Döndürülen şekli y ekseni etrafında döndürün (x ördinatlarını ters çevirin) | 
| y | Döndürülen şekli x ekseni etrafında çevirin (y koordinatlarını ters çevirin) | 

Hem x hem de y flip özelliğinde belirtilebilir.

Örneğin, **stil**='... flip:x y' yazarsanız, şekli hem x hem de y ekseninde çevirebilirsiniz.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Özet

Öğrendiklerinize bağlı olarak, şu adımları izleyerek bir şekli Web sayfasına tam olarak yerleştirebilirsiniz:

- Şeklin Web sayfasında nerede görünmesini istediğinize ve şeklin boyutuna karar verin.
- Temel noktayı belirlemek için ='position:relative (veya relative)' stilini belirtin.
- Temel noktadan uzaklığı belirtmek için sol  ve **üst**kullanın.
- Şekli içeren kutunun boyutunu belirtmek için **genişlik**ve**yükseklik**kullanın.
- Şeklin z sırasını belirtmek için **z dizini**kullanın.

---

## web workshop ::  how to use vml on web pages ::  :: scaling shapes
`web-workshop---how-to-use-vml-on-web-pages----scaling-shapes.md`

					

					

VML kullanarak Bir Web sayfasında şekil çizmeyi ve renklendirmeyi öğrendinsiniz. Bu konu başlığında şekillerin istediğiniz boyuta nasıl ölçeklendirileceğini göstereceğiz.

VML, [CSS2 belirtimi](https://www.w3.org/TR/PR-CSS2/)[Görsel İşleme Modeli Ayrıntıları](https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html) bölümünde tanımlanan söz dizimini kullanarak, bir şeklin içeriğinin içeren kutu içinde işlenmesini (çizilmesi) sağlayacak şekilde içeren kutunun boyutunu belirtir. İçeren kutunun boyutunu tanımlamak için **genişlik** ve **yükseklik** stil özniteliklerini kullanabilirsiniz.

Örneğin, bir oval çizer ve 'width:75pt;height:100pt' **stilini**olarak belirttiğinizde, oval, aşağıdaki şekilde olduğu gibi 75 punta (genişlik) ve 100 punta (yükseklik) boyutunda bir kutu içinde çizilir.

              ![oval1.gif (660 bayt)](images/oval1.gif) 

              

```
<v:oval style='width:75pt;height:100pt'
fillcolor="red" />
```
Boyutu **stiline**='width:120pt;height:140pt' olarak değiştirirseniz, oval, aşağıdaki resimde gösterildiği gibi, yeni içeren kutu içinde 120 punto (genişlik) ve 140 punto (yükseklik) olacak şekilde ölçeklendirildiğinden büyür.

              ![oval2.gif (966 bayt)](images/oval2.gif) 

              

```
<v:oval style='width:120pt;height:140pt'
fillcolor="red" />
```
              **stilini**='width:60pt;height:40pt' olarak değiştirirseniz, aşağıdaki resimde gösterildiği gibi oval, 60 puan (genişlik) ve 40 puan (yükseklik) boyutundaki yeni kutu içinde ölçeklendirildiği için daha küçük hale gelir.

              ![oval3.gif (394 bayt)](images/oval3.gif) 

              

```
<v:oval style='width:60pt;height:40pt'
fillcolor="red" />
```

---

## web workshop ::  how to use vml on web pages ::  :: coloring shapes
`web-workshop---how-to-use-vml-on-web-pages----coloring-shapes.md`

					

					

Önceki bölümlerde de belirttiğimiz gibi, bir rengi kırmızıyla temsil etmek için "kırmızı", mavi rengi temsil etmek için "mavi"yi vb. kullanabilirsiniz. Bu konu başlığında, şekillerin istediğiniz renkte nasıl çizileceğini göstereceğiz.

VML, HTML ve CSS renk söz dizimlerini genişletir. BIR VML öğesinin öznitelik türü renk olduğunda (**dolgu rengi** ve **strokecolor** gibi), [anahtar sözcük renk adı](web-workshop---how-to-use-vml-on-web-pages----coloring-shapes.html#keyword-color-name) veya [RGB üçlü](web-workshop---how-to-use-vml-on-web-pages----coloring-shapes.html#rgb-triplet)kullanarak rengi ifade edebilirsiniz.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Anahtar Sözcük Renk Adı

HTML 4.0, anahtar sözcük renk adlarının listesini tanımlar. Açık mavi, siyah, mavi, fuşya, gri, yeşil, limon yeşili, bordo, lacivert, zeytin, mor, kırmızı, gümüş, deniz mavisi, beyaz ve sarıdır. Bu 16 rengin RGB değeri [HTML 4.0 belirtiminde](https://www.w3.org/TR/2018/SPSD-html401-20180327/types.html#h-6.5) tanımlanır.

Örneğin, `fillcolor="yellow"`belirterek sarıyla dolu bir dikdörtgen çizebilir ve aşağıdaki VML gösteriminde gösterildiği gibi `strokecolor="blue"`belirterek mavi bir ana hat verebilirsiniz:

              ![color1.gif (305 bayt)](images/color1.gif) 

              

```
<v:rect style='width:120pt;height:80pt;'
fillcolor="yellow" strokecolor="blue"/>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## RGB Üçlü

Eğer renk adı [anahtar kelime değilse, rengi RGB ondalık üçlü veya RGB onaltılık üçlü olarak ifade edebilirsiniz. RGB üçlüleri ile, rengin kırmızı, yeşil ve mavi bileşenleri için değerler belirtebilir, her bileşeni ondalık olarak 0 ile 255 arasında veya onaltılık olarak 00 ile FF arasında bir değere ayarlayabilirsiniz.](web-workshop---how-to-use-vml-on-web-pages----coloring-shapes.html#keyword-color-name)

Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi `fillcolor="rgb(253,249, 186)"` veya `fillcolor="#FDF9BA"`belirterek ondalık olarak 253, 249, 186 RGB değeriyle özelleştirilmiş bir renkle doldurulmuş bir dikdörtgen oluşturabilirsiniz. Onaltılık olarak 253 değeri FD, 249 F9, 186 ise BA olur.

              ![color2.gif (305 bayt)](images/color2.gif) 

              

```
<v:rect style='width:120pt;height:80pt;'
fillcolor="#FDF9BA" strokecolor="blue"/>
```
Onaltılık rgb XXYYZZ gibi bir desene sahipse, XYZ olarak kısaltabilirsiniz. Örneğin, "#66FF99" "#6F9" olarak yazılabilir.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Özet

VML'de, aşağıdaki biçimlerden birinde bir rengi temsil edebilirsiniz:

- fillcolor="blue"
- fillcolor="rgb(0,0,255)"
- fillcolor="#0000ff"

---

## web workshop ::  how to use vml on web pages ::  :: grouping shapes
`web-workshop---how-to-use-vml-on-web-pages----grouping-shapes.md`

					

					

Öğrendiğiniz gibi, VML kullanarak tek tek şekilleri kolayca çizebilirsiniz. Bu bölümde, şekilleri birlikte gruplandırmanın faydalarını ve şekilleri nasıl gruplandıracağımızı açıklayacağız.

Ölçeklendirilmesi, taşınması veya birlikte döndürülmüş olması gereken birçok şekliniz varsa, her şekil için öznitelikleri ayrı ayrı ayarlamayı yorucu bulursunuz. Ayrıca hata payınızı artırırsınız. Şekilleri gruplandırabilir ve ardından tüm grubun özniteliklerini ayarlayabilirseniz daha iyi olur.

VML'de, bir birim olarak dönüştürülebilmeleri için birçok şekli gruplandırmak için `<group>` öğesini kullanabilirsiniz. Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi, iki şekli kolayca birlikte gruplandırabilirsiniz.

```
<v:group id="GroupA" style='position:relative;left:10pt;top:20pt;
width:150pt;height:100pt; ...>
   <v:shape id="Shape1"...></v:shape>
   <v:shape id="Shape2"...></v:shape>
</v:group>
```
Şekiller gruplandırıldığında, grubun [yerel koordinat alanını](web-workshop---how-to-use-vml-on-web-pages----local-coordinate-space.html) kullanırlar. Bu nedenle, bir grup içindeki şekiller ölçeklendirilebilir ve birlikte taşınabilir. Yerel Koordinat Alanı Kullan konusunda daha fazla örnek göreceksiniz.

Bir grubun içinde, istediğiniz sayıda şekil veya gruba sahip olabilirsiniz. Bir grup başka bir grubun içinde olduğunda buna "iç içe grup" denir. İç içe geçme düzeylerinde sınırlama yoktur.

Örneğin, aşağıdaki satırlarda 3 düzeyli iç içe grup gösterilmektedir. Şekil3 ve Şekil4, GroupC'dedir. Shape2 ve GroupC, GroupB içindedir. Şekil1 ve GrupB, GroupA'dadır.

```
<body>
   <v:group id="GroupA"...>
      <v:shape id="Shape1"...></v:shape>
      <v:group id="GroupB"...>
         <v:shape id="Shape2"...></v:shape>
         <v:group id="GroupC"...>
            <v:shape id="Shape3"...></v:shape>
            <v:shape id="Shape4"...></v:shape>
         </v:group>
      </v:group>
   </v:group>
</body>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858388).

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Özet

              `<group>` öğesini kullanarak birçok şekli tek bir birim olarak dönüştürülebilmeleri için birlikte gruplandırabilirsiniz.

---

## web workshop ::  how to use vml on web pages ::  :: local coordinate space
`web-workshop---how-to-use-vml-on-web-pages----local-coordinate-space.md`

					

					

Öğrendiğiniz gibi, bir şeklin veya grubun içeriğinin işlendiği bir kutunun boyutunu tanımlamak için **genişlik** ve **yükseklik** stil özniteliklerini belirtebilirsiniz. Bu konuda, Yerel Koordinat Alanı'nın ne olduğunu ve şekilleri ölçeklendirmek için VML'de nasıl kullanıldığını açıklayacağız.

Kılavuz kağıdının bir parçasına bir inç x 2 inç dikdörtgen çizmeniz istenirse, ilk olarak nereden başlayacağınızı (başlangıç noktası) belirlersiniz. Ardından, bir inçi kılavuz kağıdının hücrelerine (koordinat) eşlemeyi öğreneceksiniz.

Benzer şekilde, bir şeklin veya grubun içeriği bir Web sayfasındaki içerik kutusu içinde işlendiğinde, kaynak nokta ve koordinat tanımlanmalıdır. VML, her şeklin veya grubun kendi kaynak noktasını ve koordinatını tanımlamasına izin vermek için Yerel Koordinat Alanı sağlar. Koordinat alanı belirtmezseniz, varsayılan alan kullanılır. Varsayılan olarak, başlangıç noktası kapsayıcı kutunun sol üst köşesinde başlar.

Örneğin, aşağıda gösterilen kırmızı oval için VML gösterimi, **coordsize** ve **coordorigin** özellik özniteliklerini belirtmez. Bu nedenle, varsayılan bir yerel koordinat alanı kullanılır. Ovalin boyutu 100 punta (genişlik) 75 punta (yükseklik) kadardır. 
              [Şekil Ölçeklendirme](web-workshop---how-to-use-vml-on-web-pages----scaling-shapes.html) konusunda öğrendiğiniz gibi, farklı bir genişlik veya yükseklik belirterek ovali yeniden boyutlandırabilirsiniz.

              ![oval1.gif (627 bayt)](images/oval1.gif) 

              

```
<v:oval style='width:100pt;height:75pt' fillcolor="red">
</v:oval>
```
Şekil daha karmaşık hale geldiğinde veya çeşitli şekilleri gruplandırmak ve birlikte ölçeklendirmek istediğinizde, VML'de sağlanan Yerel Koordinat Alanı özelliğini kullanmanız gerekir.

Her şekil veya grup için, şeklin veya grubun yerel koordinat alanını tanımlamak için **coordsize** ve **coordorigin** özellik özniteliklerini kullanabilirsiniz. 
              **coordsize** özniteliği, içeren kutunun genişliği ve yüksekliği boyunca birim sayısını belirtir. 
              **coordorigin** özniteliği, içeren kutunun sol üst köşesindeki koordinatı tanımlar. Konumla ilgili tüm bilgiler (genişlik, yükseklik, sol, üst, yol vb.) Yerel Koordinat Alanı'ndaki birim açısından ifade edilir.

Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi, `width: 100pt; height: 100pt;` şeklin kapsandığı kutunun boyutunu 100 nokta olarak tanımlar.

              ![cord1.gif (836 bayt)](images/cord1.gif) 

              

```
<v:shape style='position:relative;left:10pt;top:5pt; width:100pt; height:100pt;'
coordsize="21600,21600" path="m10800,0l0,10800,10800,21600,21600,10800xe"
fillcolor="red" strokecolor="blue" strokeweight="2pt">
</v:shape>
```
- 
              `coordsize="21600,21600"`şeklin Yerel Koordinat Alanı boyutunu 21600 birim ile 21600 birim olarak tanımlar. Bu nedenle, Yerel Koordinat Alanı'ndaki bir birim 216/1/216 noktasına eşdeğerdir.
- 
              `path="m10800,0l0,10800,10800,21600,21600,10800xe"`şeklin ana hattını elmas şekil olarak tanımlar. Öğrendiğimiz gibi, konumla ilgili tüm bilgiler (genişlik, yükseklik, sol, üst, yol vb.) Yerel Koordinat Alanı'ndaki birim açısından ifade edilir. Bu nedenle,`<path>`10800, 50 noktaya eşdeğer olan 10800 birim anlamına gelir.

Bu baklava şeklini yeniden boyutlandırmak istediğinizde, yalnızca farklı bir genişlik veya yükseklik belirtin; bu kadar; `<path>`içindeki hiçbir değeri değiştirmenize gerek yok. Bu karmaşık şekil için, Yerel Koordinat Alanı özelliğini kullanmadıysanız, yeniden boyutlandırmak istediğinizde `<path>` içindeki her değeri değiştirmeniz gerekir.

Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi baklava şeklini, yalnızca farklı bir genişlik veya yükseklik belirterek ölçeklendirebilirsiniz.

              ![cord2.gif (1692 bayt)](images/cord2.gif) 

              

```
<v:shape style='position:relative;left:10pt;top:5pt;width:200pt; height:200pt;'
coordsize="21600,21600" path="m10800,0l0,10800,10800,21600,21600,10800xe"
fillcolor="red" strokecolor="blue" strokeweight="2pt">
</v:shape>
```
Ayrıca, `<group>` öğesinde Yerel Koordinat Alanı'nı kullanarak gruptaki tüm şekillerin içeriğinin aynı koordinata göre birlikte ölçeklendirilmesini sağlayabilirsiniz. Ardından, bir şekil grubunu ölçeklendirmek veya taşımak istediğinizde, grubun genişliğini ve yüksekliğini değiştirin veya **coordsize** ve **coordorigin** ayarlarını değiştirin.

Örneğin, aşağıdaki VML gösteriminde `<v:group style='... width:200pt;height:200pt;'>`, grubun içeren kutusunun boyutunu 200 puan x 200 puan olarak tanımlar.

              ![cord3.gif (645 bayt)](images/cord3.gif) 

              

```
<v:group style='position:relative;left:1pt;top:2pt;width:200pt; height:200pt;'
coordsize="1000,1000" coordorigin="-500,-500">
<v:oval style='position:relative;left:0;top:0;width:400;height:300;' fillcolor="red" />
<v:roundrect style='position:relative;left:0;top:0;width:250;height:200;' fillcolor="green" />
</v:group>
```
- 
              `coordsize="1000,1000"`, grubun Yerel Koordinat Alanı boyutunu 1000 birim ile 1000 birim olarak tanımlar. Bu nedenle, Yerel Koordinat Alanı'ndaki 1 birim 1/5 noktasına eşdeğerdir.
- 
              `coordorigin="-500,-500"`, içeren kutunun sol üst köşesini "-500, -500" olarak tanımlar. Bu nedenle, içeren kutunun içindeki koordinat sistemi x ekseni boyunca -500 ile 500 arasında ve y ekseni boyunca -500 ile 500 arasında değişir. Başka bir deyişle, içeren kutunun merkezi "0, 0" şeklindedir.
- 
              `<v:oval style='... width:400;height:300;'>`, kırmızı oval için içeren kutunun boyutunu 400 birim (genişlik) ile 300 birim (yükseklik) olarak tanımlar. Yerel Koordinat Alanı'ndaki bir birim 1/5 noktaya eşdeğer olduğundan, kırmızı oval için kapsayıcı kutunun boyutu 80 punto (genişlik) ile 60 punto (yükseklik) arasında olur.

Benzer şekilde, yeşil yuvarlak dikdörtgenin içindeki kutunun boyutu 50 punta (genişlik) ve 40 punta (yükseklik) şeklindedir.

Hem kırmızı ovali hem de yeşil yuvarlamayı yeniden boyutlandırmak istediğinizde, `<v:group style='... width:200pt;height:200pt;'>`değiştirmeniz yeterlidir. İşte bu kadar, iki şeklin boyutunu tek tek değiştirmeniz gerekmez.

Örneğin, `<v:group style='... width:200pt;height:200pt;'>``<v:group style='... width:300pt;height:300pt;'>`olarak değiştirirseniz, şekiller aşağıdaki resimde gösterildiği gibi büyür:

              ![cord4.gif (943 bayt)](images/cord4.gif) 

              

Şekillerin farklı konumlandırıldığını da fark edebilirsiniz. Bunun nedeni, şekillerin içeren kutunun ortasında yer alan "0, 0"dan çizilmesidir. İçeren kutuyu büyüttğünüz için, içeren kutunun merkezi de taşınır.

aşağıdaki resimde gösterildiği gibi `coordorigin="-500,-500"``coordorigin="0,0"`olarak değiştirirseniz, kırmızı ovalin ve yeşil yuvarlamanın yeni konuma kaydırıldığını fark edersiniz. Bunun nedeni, "0, 0" öğesinin artık içeren kutunun sol üst köşesinde bulunmasıdır.

              ![cord5.gif (648 bayt)](images/cord5.gif) 

              

Ayrıca, içeren kutunun kırpma alanı oluşturmadığını da unutmayın. Grafikler, içeren kutunun sınırlarının dışına çizilebilir. İçeren kutu yalnızca yerel koordinat alanını sayfa alanına eşlemek için kullanılır.

Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858382).

---

## web workshop ::  how to use vml on web pages ::  :: using predefined shapes
`web-workshop---how-to-use-vml-on-web-pages----using-predefined-shapes.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

As you've learned, you can use the `<oval>` element of VML to create a simple oval. VML provides several other predefined elements. In this topic, we will illustrate how to draw graphics by using these elements.

In this topic:

## rect

You can use the `<rect>` element to draw a rectangle. You can then customize the rectangle by specifying different property attributes.

For example, you can draw a rectangle that is filled with blue by specifying **fillcolor**="blue", and give it a 3.5-point red outline by specifying **strokecolor**="red" **strokeweight**="3.5pt", as shown in the following VML representation:

![rect1.gif (485 bytes)](images/rect1.gif)

```
<v:rect style='width:100pt;height:75pt' fillcolor="blue"
strokecolor="red" strokeweight="3.5pt"/>
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858405) . (Note: The VML specification doesn't have a bookmark for the `<rect>` element.)

![back to top](images/top.gif) Back to top

 Back to top

## roundrect

You can use the `<roundrect>` element to draw a rectangle with rounded corners. You can then customize the rounded rectangle by specifying different property attributes.

For example, you can draw a rectangle that has rounded corners 30% of half the smaller dimension of the rectangle by specifying **arcsize**="0.3", fill it with yellow by specifying **fillcolor**="yellow", and give it a 2-point red outline by specifying **strokecolor**="red" **strokeweight**="2pt", as shown in the following VML representation:

![roundrect1.gif (622 bytes)](images/roundrect1.gif)

```
<v:roundrect style='width:100pt;height:75pt"
arcsize="0.3" fillcolor="yellow"
strokecolor="red" strokeweight="2pt"/>
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858405) .

![back to top](images/top.gif) Back to top

 Back to top

## line

You can use the `<line>` element to create a straight line. You can then customize the line by specifying different property attributes.

For example, you can draw a horizontal line by specifying **from**="20pt,20pt" **to**="100pt,20pt", and make it 2-point and red by specifying **strokecolor**="red" **strokeweight**="2pt", as shown in the following VML representation:

![line1.gif (88 bytes)](images/line1.gif)

```
<v:line from="20pt,20pt" to="100pt,20pt" '
strokecolor="red" strokeweight="2pt">
```
You can draw a vertical or diagonal line by simply specifying different values for the **from** and **to** property attributes, as shown in the following VML representation:

![line2.gif (86 bytes)](images/line2.gif)

```
<v:line from="20pt,20pt" to="20pt,100pt"
strokecolor="red" strokeweight="2pt">
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858402) .

![back to top](images/top.gif) Back to top

 Back to top

## polyline

You can use the `<polyline>` element to define shapes that are created from connected line segments. You can then customize the shape by specifying different property attributes.

For example, to draw the shape shown in the following picture, you can type the following VML representation:

![polyline1.gif (957 bytes)](images/polyline1.gif)

```
<v:polyline points="18pt,54pt,90pt,-9pt,180pt,63pt,261pt,27pt"
strokecolor="red" strokeweight="2pt"/>
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858403) .

![back to top](images/top.gif) Back to top

 Back to top

## curve

You can use the `<curve>` element to draw a cubic bézier curve. You can then customize the curve by specifying different property attributes.

For example, to draw a curve as shown in the following picture, you can type the following VML representation:

![curve1.gif (992 bytes)](images/curve1.gif)

```
<v:curve style='position:relative'
from="0,0" control1="100pt,100pt" control2="200pt,100pt"
to="300pt,0" strokecolor="red" strokeweight="3pt"/>
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858404) .

![back to top](images/top.gif) Back to top

 Back to top

## arc

You can use the `<arc>` element to draw an arc that is defined as a segment of an oval. The arc is defined by the intersection of the oval with the start and end radius vectors given by the angles. The angles are calculated by using the properties of a circle (width equal to height), then scaled anisotropically to the desired width and height.

For example, you can draw an arc that starts at 0 degrees and ends at 90 degrees by specifying **startangle**="0" **endangle**="90", as shown in the following VML representation:

![arc1.gif (410 bytes)](images/arc1.gif)

```
<v:arc style='width:100pt;height:100pt'
startangle="0" endangle="90"
strokecolor="red" strokeweight="2pt"/>
```
You can change the arc by specifying different **startangle** and **endangle** values, as shown in the following VML representation:

![arc2.gif (608 bytes)](images/arc2.gif)

```
<v:arc style='width:100pt;height:100pt'
startangle="0" endangle="180"
strokecolor="red" strokeweight="2pt"/>
```
![arc3.gif (807 bytes)](images/arc3.gif)

```
<v:arc style='width:100pt;height:100pt'
startangle="0" endangle="270"
strokecolor="red" strokeweight="2pt"/>
```
For more information about this element, see the [VML specification](https://WWW.w3.org/TR/NOTE-VML#-toc416858407) .

![back to top](images/top.gif) Back to top

 Back to top

## Summary

You can use VML predefined elements such as `<oval>`, `<line>`, `<polyline>`, `<curve>`, `<rect>`, `<roundrect>`, and `<arc>` to easily draw graphics on a Web page, and then customize those graphics by simply changing their property attributes.

---

## web workshop ::  how to use vml on web pages ::  :: appendix
`web-workshop---how-to-use-vml-on-web-pages----appendix.md`

					

					

Tarayıcılara VML'ye özgü bir işlemciye veri dağıtmayı bildirmek için ad alanları ve davranış stilleri gibi bazı bilgileri yazmanız gerekir. Daha sonra VML kullanarak `<BODY>` bölgeye grafik yazabilirsiniz.

Bu konuda:

- ad alanlarını 
- 
              [Davranış Stilleri](web-workshop---how-to-use-vml-on-web-pages----appendix.html#behavior-styles)

## Ad Alanları

XML mekanizması, bir öğenin geldiği ad alanını gösterir. HTML'de ayrıştırmadan XML'de ayrıştırmaya geçerseniz, bu mekanizma HTML içindeki anahtarı gösterir.

VML işlemcinizin işlemcisine XML ad alanı için gereken bilgileri sorun.

VML işlemek için Microsoft Internet Explorer kullanıyorsanız, `<HTML>` etiketine her zaman aşağıdaki satırı yazın:

```
<html xmlns:v="urn:schemas-microsoft-com:vml">
```
Bu bilgiler, Internet Explorer'a ön ek `v:`bir XML etiketini ayrıştırırken "urn:schemas-microsoft-com:vml" ad alanına geçmesini ve sonuçta elde edilen verileri VML işlemcisine teslim etmelerini söyler.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Davranış Stilleri

VML, Microsoft Internet Explorer'da varsayılan bir davranış olarak tanımlanır.

VML'yi işlemek için her zaman `<HEAD>` bölgesine aşağıdaki satırları yazın:

```
<style>
v\:* { behavior: url(#default#VML); display:inline-block}
</style>
```
VML, Internet Explorer'da VGX.DLL aracılığıyla uygulanır. Tarayıcıyı ilk yüklemeniz VML davranışı içermiyorsa, bunu bir seçenek olarak eklemeniz gerekebilir. 
              `<object>` etiketi eklemeniz gerekmez.

---

## msdn online vector markup language object model reference
`msdn-online-vector-markup-language-object-model-reference.md`

					

					

Bu konuda:

- 
              [Giriş](msdn-online-vector-markup-language-object-model-reference.html#introduction)
- 
              [Örnek](msdn-online-vector-markup-language-object-model-reference.html#example)
- VML [ayarlama](msdn-online-vector-markup-language-object-model-reference.html#setting-up-vml)
- VML OM Başvurusu 
- Şekil Öğesi [alt öğelerini](msdn-online-vector-markup-language-object-model-reference.html#subelements-of-the-shape-element)- 
              [Background öğesi](msdn-online-vector-markup-language-object-model-reference.html#background-element)
- 
              [Ekstrüzyon öğesi](msdn-online-vector-markup-language-object-model-reference.html#extrusion-element)
- 
              [Dolgu öğesi](msdn-online-vector-markup-language-object-model-reference.html#fill-element)
- 
              [Group öğesi](msdn-online-vector-markup-language-object-model-reference.html#group-element)
- imagedata öğesini 
- 
              [Path öğesi](msdn-online-vector-markup-language-object-model-reference.html#path-element)
- 
              [Gölge öğesi](msdn-online-vector-markup-language-object-model-reference.html#shadow-element)
- 
              [Eğme öğesi](msdn-online-vector-markup-language-object-model-reference.html#skew-element)
- 
              [Stroke öğesi](msdn-online-vector-markup-language-object-model-reference.html#stroke-element)
- TextPath öğesini 
 
- 
              
- VML Nesne Modeli [Kullanılan](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model)Veri Türleri

## Giriş

              [Vektör İşaretleme Dili (VML)](https://www.w3.org/TR/NOTE-datetime.html), vektör grafik bilgilerini görüntülemek amacıyla HTML'yi genişletmek için [XML](https://www.w3.org/TR/REC-xml.mdl) kullanan metin tabanlı bir dildir. VML Belge Nesne Modeli (DOM), belge öğelerinin işlemesi için programlı bir arabirim tanımlar. Bu, kullanıcının platform ve dilden bağımsız arabirim aracılığıyla vektör grafiklerini dinamik olarak oluşturmasını ve değiştirmesini sağlar. VML DOM, [Belge Nesne Modeli](https://www.w3.org/TR/REC-DOM-Level-1/) belirtimine uygundur.

VML, vektör grafik görüntüleri için temel yapı taşı olarak [Şekil](msdn-online-vector-markup-language-object-model-reference.html#shape-element) öğesini kullanır. Şekil oluşturulduktan sonra, şekli öznitelikler veya ekli alt öğeler aracılığıyla değiştirebilirsiniz. Örneğin, şeklin rengini değiştirmek için **FillColor** özniteliğine bir renk değeri atayın.

```
myshape.fillcolor = "red"
```
Bir şeklin özniteliklerinden bazıları da [ alt öğeleridir ve aşağıdakiler de dahil olmak üzere kendi özniteliklerine sahiptir:](https://learn.microsoft.com/tr-tr/windows)

- arka plan 
- 
              [Ekstrüzyon](msdn-online-vector-markup-language-object-model-reference.html#extrusion-element)
- doldurma 
- 
              [Grup](msdn-online-vector-markup-language-object-model-reference.html#group-element)
- imagedata 
- 
              [Yol](msdn-online-vector-markup-language-object-model-reference.html#path-element)
- gölge 
- 
              [Eğme](msdn-online-vector-markup-language-object-model-reference.html#skew-element)
- 
              [Vuruş](msdn-online-vector-markup-language-object-model-reference.html#stroke-element)
- TextPath 

VML OM, parametreleri tanımlamak için [birkaç](https://learn.microsoft.com/tr-tr/windows) veri türü kullanır. "Vg" ön ekli veri türleri sabit listeleridir ve "IVg" ön ekleri nesnelerdir. Liste için buraya tıklayın. Küçük veri türleri belirli parametrelerle listelenir.

## Örnek

Aşağıdaki VBScript kodu basit bir şeklin nasıl oluşturulacağını gösterir:

```
        Set MyRect = Document.CreateElement("v:Rect")
        Set R = MyDiv.AppendChild(MyRect)
        R.Style.Position = "absolute"
        R.Style.Width = 20
        R.Style.Height = 20
        R.Style.Top = 50
        R.Style.Left = 50
        R.FillColor = "red"
```
Yukarıdaki örnekte, CreateElement Belge Nesne Modeli yöntemi kullanılarak bir şekil oluşturulur. Şekil, VML önceden tanımlanmış bir Düzeltme şeklidir. Nesne mevcut olsa da, belgeye eklenene kadar belgenin parçası olamaz. 
              **AppendChild** yöntemi kullanılarak Rect, MyDiv adlı bir **DIV** öğesinin alt öğesi yapılır. Şekle belirli bir boyut vermek için birkaç minimum stil özniteliği (**Position**, **Width**, **Height**, **Top**, **Left**) ayarlanır. Son olarak, **FillColor** özniteliğiyle bir renk atanır. Belge Nesne Modeli arabirimleriyle çalışabilen herhangi bir betik dilinin veya dilin kullanılabileceğini unutmayın.

## VML'i ayarlama

VML'nin bir uygulaması Microsoft Internet Explorer 5.0 veya üzerini içerir. Web sayfasında işleme nesnesini doğru ayarlamak için aşağıdaki eklemelerin yapılması gerekir:

- Şemanın ilk <HTML> etiketinde aşağıdaki gibi ayarlanması gerekir: - `<HTML xmlns:v="urn:schemas-microsoft-com:vml">`
- İşleme davranışı belgenin stilinin bir parçası olmalıdır: - `<STYLE> v\:* { behavior: url(#default#VML); display:inline-block} </STYLE>`

Aşağıda, bir şeklin dinamik oluşturulmasını gösteren VML için doğru ayarlanmış örnek bir HTML Web sayfası gösterilmektedir.

```
<HTML xmlns:v="urn:schemas-microsoft-com:vml">
<HEAD>
<STYLE>
v\:* { behavior: url(#default#VML); display:inline-block}
</STYLE>
<TITLE>VML Sample</TITLE>
</HEAD>
<BODY>
<DIV id="MyDiv"></DIV>
<SCRIPT ID="MYSCRIPT" LANGUAGE="VBScript">
<!--
Set MyRect = Document.CreateElement("v:Rect")
Set R = MyDiv.AppendChild(MyRect)
R.Style.Position = "absolute"
R.Style.Width = 20
R.Style.Height = 20
R.Style.Top = 50
R.Style.Left = 50
R.FillColor = "red"
-->
</SCRIPT>
</BODY>
</HTML>
```
Beta sürümlerde bir ActiveX nesne etiketi ve farklı bir davranış stili gerektiğini unutmayın.

## VML OM Başvurusu

Bu başvuru, [Shape](msdn-online-vector-markup-language-object-model-reference.html#shape-element) öğesini, [alt öğelerini ve VML nesne modeli tarafından kullanılan ](https://learn.microsoft.com/tr-tr/windows)[ veri türlerini tanımlar.](https://learn.microsoft.com/tr-tr/windows)

### Şekil öğesi

Şekiller, Vektör İşaretlemeyi Dili (VML) tarafından tanımlanan grafik görüntülerin yapı taşlarıdır. Şekil en üst düzey öğedir ve birçok alt öğe her şeklin doğasını tanımlamaya yardımcı olur.

VML önceden tanımlanmış şekiller sağlar:

Şekil Özniteliklerini

- 
              **Arc**
- Eğri
- 
              **Satır**
- PolyLine
- 
              
- RoundRect

| Alt öğesi | Açıklama | 
|---|---|
| Akyol | [IVgAdjustments](msdn-online-vml-ivgadjustments-data-type.html). Şeklin yolunu tanımlayan kılavuz formüllerinin parametreleri olan virgülle ayrılmış sayılar listesi. Varsayılan değerlerin kullanılmasına izin vermek için değerler atlanabilir. En fazla 8 ayarlama değeri olabilir. | 
| Alt | Dizgi. Şekille ilişkili alternatif metin. Grafik olmayan gözatma için kullanılır. | 
| Düğme | VgTriState [. Tıklamada düğme davranışını görüntüler.](msdn-online-vml-vgtristate.html) | 
| BWMode | [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html). Şeklin uygulamalarda siyah beyaz görünümde nasıl işleneceğini veya siyah beyaz yazıcılara yazdırıldığında nasıl işleneceğini belirler. Değerler şunlardır:Color,Auto,GrayScale,LightGrayScale,InverseGray,GrayOutline,BlackTextAndLines,HighContrast,Black,WhiteUndrawn. Varsayılan: otomatik . | 
| BWNormal | VgBlackWhiteMode. BWMode Otomatik olduğunda, şeklin normal siyah beyaz olarak nasıl işlendiği için bu özelliğe başvurulur. Değerler şunlardır: Color,Auto,GrayScale,LightGrayScale,InverseGray,GrayOutline,BlackTextAndLines,HighContrast,Black,WhiteUndrawn. Varsayılan: otomatik . | 
| BWPure | VgBlackWhiteMode. BWMode Otomatik olduğunda, şeklin saf B/W olarak nasıl işlendiği için bu özelliğe başvurulur. Değerler şunlardır: Color,Auto,GrayScale,LightGrayScale,InverseGray,GrayOutline,BlackTextAndLines,HighContrast,Black,WhiteUndrawn. Varsayılan: otomatik . | 
| Alt Şekiller | IVgGroupShapes. Bu gruptaki diğer şekiller koleksiyonu. Bu koleksiyon standart Length ve Item yöntemlerini destekler. | 
| Chromakey | [IVgColor](msdn-online-vml-ivgcolor.html). Saydam olacak ve şeklin arkasındaki her şeyi gösterecek bir renk değeri. | 
| Denetim1 | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Eğri için denetim noktası. | 
| Denetim2 | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Eğri için denetim noktası. | 
| CoordOrigin | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html)Kapsayıcı dikdörtgeninin sol üst köşesindeki koordinatlar. 0 ile sonsuz arasında bir aralık. | 
| CoordSize | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Bu şeklin başvuru dikdörtgeninin içindeki koordinat alanının genişliği ve yüksekliği. Belirtilmezse, dikdörtgenin genişliği ve yüksekliğiyle aynıdır. 0 ile sonsuz arasında bir aralık. Varsayılan: "1000.1000". | 
| EndAngle | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Şeklin bitiş açısı. | 
| Ekstrüzyon | IVgExtrusion. Bu şekil için Ekstrüzyon nesnesi değerini belirtir. Ayrıntılar için [Ekstrüzyon](msdn-online-vml-extrusion-element.html)öğesine bakın. | 
| Doldurmak | VgFillFormat. Bu şeklin dolgu değerini belirtir. Daha fazla ayrıntı için [Fill](msdn-online-vml-fill-element.html)öğesine bakın. | 
| FillColor | [IVgColor](msdn-online-vml-ivgcolor.html). Bu şeklin yolunu doldurmak için kullanılacak fırçanın birincil rengi. | 
| Dolu | VgTriState [. True ise, şekli tanımlayan yol doldurulur. Varsayılan olarak, daha karmaşık dolgu özellikleri belirten bir Dolgu alt öğesi olmadığı sürece düz bir renk kullanılarak doldurulur. False ise, dolgu saydamdır.](msdn-online-vml-vgtristate.html) | 
| Flip | VgFlipOrientation. Değerler şunlardır: X Y XY YX | 
| ForceDash | VgTriState [. Bir şekil için çizgi ve dolgu olmadığında kesikli ana hattın işlenmesi gerektiğinin göstergesi. Bu davranış genellikle görünmez şekillerin görüntü haritasında olduğu gibi seçilip çalıştırılabilmeleri için uygulamaları düzenlerken görünür hale getirmek için yararlıdır.](msdn-online-vml-vgtristate.html) | 
| Formül | IVgFormulas. Bir şekli tanımlayan formül dizisi. | 
| Kaynak | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Satırın başlangıç noktası. | 
| HRef | dize [. Bu şekle tıklandığında atlanan URL.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| ImageData | IVgImageData. Şekil bir resimse resim bilgileri. Daha fazla bilgi için ImageData öğesine bakın. | 
| Açık | VgTriState [. Düz çizgi segmentinin tutamaçlarında olduğu gibi sol üst ve sağ alt hariç tüm tutamaçları gizler.](msdn-online-vml-vgtristate.html) | 
| Opak -lık | VgFraction [. Şeklin tamamının opaklığı. 0,0 ile 1,0 arasında bir sayı.](msdn-online-vml-vgfraction-data-type.html) | 
| Yol | IVgPath. Yolu tanımlayan komutları içeren bir dize. | 
| Nokta | [IVgPoints](msdn-online-vml-ivgpoints-data-type.html). Şekil tanımlayan nokta koleksiyonu. | 
| Yazdırmak | VgTriState [. True ise, bu şeklin yazdırılması amaçlanır.](msdn-online-vml-vgtristate.html) | 
| Rotasyon | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Şeklin dönüşünü ayarlar. Değer şekil stiline yayılır. | 
| Ölçeklemek | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Şekil ölçeği. | 
| Gölge | IVgShadow. Bu şeklin gölgesini belirtir. Ayrıntılar için [Gölge](msdn-online-vml-shadow-element.html)öğesine bakın. | 
| Spt | Ayrılmış. | 
| StartAngle | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Şeklin başlangıç açısı. | 
| Okşamak | VgStrokeFormat. Ayrıntılar için bkz. Stroke öğesi. | 
| StrokeColor | [IVgColor](msdn-online-vml-ivgcolor.html). Bu şeklin yolunu konturlamak için kullanılacak fırçanın birincil rengi. | 
| Okşadı | VgTriState [. True ise, şekli tanımlayan yol konturlanır.](msdn-online-vml-vgtristate.html) | 
| StrokeWeight | VGLength [. Yolu konturlamak için kullanılacak fırçanın genişliği. 0 ile 1584 arasında değişir.](msdn-online-vml-vglength.html) | 
| TextPath | IVgTextPath. Şeklin TextPath nesnesini belirtir. Daha fazla bilgi için [TextPath](msdn-online-vml-textpath-element.html)öğesine bakın. | 
| Hedef | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Satırın bitiş noktası. | 
| Tür | Dizgi. Şekil türü. | 

## Şekil Öğesinin Alt Öğeleri

Aşağıdaki alt öğeler VML nesne modelinin bir parçasıdır.

- arka plan 
- 
              [Ekstrüzyon](msdn-online-vector-markup-language-object-model-reference.html#extrusion-element)
- doldurma 
- 
              [Grup](msdn-online-vector-markup-language-object-model-reference.html#group-element)
- imagedata 
- 
              [Yol](msdn-online-vector-markup-language-object-model-reference.html#path-element)
- gölge 
- 
              [Eğme](msdn-online-vector-markup-language-object-model-reference.html#skew-element)
- 
              [Vuruş](msdn-online-vector-markup-language-object-model-reference.html#stroke-element)
- TextPath 

### Arka plan öğesi

VML dolguları kullanılarak sayfanın arka planının doldurulması açıklanır.

| Öznitelik | Açıklama | 
|---|---|
| BWMode | [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html). Şeklin uygulamalarda siyah beyaz görünümde veya yazdırıldığında nasıl işleneceğini belirler. | 
| BWNormal | [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html). BWMode Otomatik olduğunda, şeklin normal siyah beyaz olarak nasıl işlendiği için bu özelliğe başvurulur. | 
| BWPure | [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html). BWMode Otomatik olduğunda, şeklin saf siyah beyaz olarak nasıl işlendiği için bu özelliğe başvurulur. | 
| Doldurmak | VgFillFormat. Bu şeklin dolgusunu belirtir. Daha fazla bilgi için bkz. [Fill](msdn-online-vml-fill-element.html)öğesi. | 
| FillColor | [IVgColor](msdn-online-vml-ivgcolor.html). Bu şeklin yolunu doldurmak için kullanılacak fırçanın birincil rengi. Fill öğesindeki Color değerinin yinelemesi. Varsayılan değer beyazdır. | 

### Ekstrüzyon öğesi

Şeklin 3-B ekstrüzyonunu açıklar.

              **Öznitelikleri**

| AutoRotationCenter | VgTriState [. True ise, 3-B nesne grubunun döndürme merkezi (aslında grupta yalnızca bir nesne vardır) otomatik olarak grubun merkezi olarak belirlenir; aksi takdirde, şeklin 0,0,0 orta olan bir bölümü olan RotationCenter parametreleri tarafından belirlenir.](msdn-online-vml-vgtristate.html) | 
| BackDepth | [
              ](msdn-online-vml-vglength.html). Geriye doğru ekstrüzyon miktarı. 0 ile 32767 arasında değişir.VgLength | 
| Parlaklık | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Sahnenin genel parlaklığı. Varsayılan değer "20.000"dir. | 
| Renk | [IVgColor](msdn-online-vml-ivgcolor.html). Ekstrüzyonun rengi. Yalnızca ColorMode Özel ise kullanılır. Aksi takdirde, Otomatik ekstrüzyon efekti rengini FillColor ile aynı olarak ayarlar. | 
| ColorMode | Vg3DColorMode. Değerler şunlardır: Otomatik (varsayılan)Töre
 | 
| Fark | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Olayın dağınık bir şekilde yansıtılan ışığa oranı. 1,0'dan küçük değerler normaldir, ancak birden yüksek değerler ilginç efektler oluşturabilir. | 
| Kenar | [VgLength](msdn-online-vml-vglength.html). Sanal yuvarlatılmış eğimli kenarın boyutunu ayarlar. Kayan nokta işaretlerinde 0 ile 32767 arasında değişir. Varsayılan değer "1pt"dir. | 
| Tarafı | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Sahnenin modelini ayarlar. Varsayılan değer "30.000"dir. | 
| ForeDepth | [VgLength](msdn-online-vml-vglength.html). İleriye doğru ekstrüzyon miktarı. 0 ile 32767 arasında değişir. | 
| LightFace | VgTriState [. Nesnenin ön yüzünün 3-B aydınlatmadaki değişikliklere yanıt verip vermeyeceğini (örneğin, bir nesne döndürüldüğünde) caydırın.](msdn-online-vml-vgtristate.html) | 
| LightHarsh | VgTriState [. Birincil ışık kaynağı için zorlu aydınlatma. Varsayılan değer False'tur.](msdn-online-vml-vgtristate.html) | 
| LightHarsh2 | VgTriState [. İkincil ışık kaynağı için zorlu aydınlatma. Varsayılan değer False'tur.](msdn-online-vml-vgtristate.html) | 
| LightLevel | VgNumber [. Birincil ışık kaynağının yoğunluğu. Varsayılan değer "38000"dir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| LightLevel2 | VgNumber [. İkincil ışık kaynağının yoğunluğu. Varsayılan değer "38000"dir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| LightPosition | Vector3D. Birincil ışık kaynağının konumu. Varsayılan değer "50000,0,10000"dir. | 
| LightPosition2 | Vector3D. İkincil ışık kaynağının konumu. Varsayılan değer "-50000,0,10000"dir. | 
| LockRotationCenter | VgTriState [. "Lockrotationcenter", grubun döndürmesinin sayfadaki y ekseni hakkında döndürme açısı[1] derece ve ardından x ekseni hakkında döndürme açısı[0] derece ile tanımlandığı anlamına gelir. LockRotationCenter False olduğunda döndürme, yönlendirmeyle tanımlanan vektör hakkında yönlendirme açısı derecelerine göre tanımlanır. Örneğin, lockrotationcenter=false orientationangle=45 orientation=(0,1,0), lockrotationcenter=true rotationangle=(0,45) ile eşdeğerdir.](msdn-online-vml-vgtristate.html) | 
| Metal | VgTriState [. Açıkça yansıtılan ışığın açık kaynak rengi yerine malzeme rengi olmasını sağlayarak nesnenin daha metalik görünmesine neden olur.](msdn-online-vml-vgtristate.html) | 
| Üzerinde | VgTriState [. Ekstrüzyon efektinin görünümünü açar ve kapatır.](msdn-online-vml-vgtristate.html) | 
| Yönelim | Vector3D. Kameranın yönü. | 
| OrientationAngle | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Kameranın yönü ile xy düzlemi arasındaki açı. | 
| Uçak | Vg3DExtrudePlane. Düzlemlerden ortogonalden ekran düzlemine ekstrüzyona izin verir. ForeDepth ve BackDepth değerlerinin emus yerine çizim birimlerinde belirtilmesi gerekir. Değerler şunlardır: XYZXYZ
 | 
| Render | Vg3DRenderMode. Değerler şunlardır: Düz (varsayılan)Tel ÇerçeveSınırlayıcıKube
 | 
| RotationAngle | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). AngleX, AngleY veya AngleZ, ShapeRotation özniteliği tarafından denetlenilir. | 
| RotationCenter | Vector3D. Döndürme merkezi. | 
| Şenlik | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Benekli yansımanın ne kadar konsantre olduğunu veya yayıldığını belirler. Yüksek bir değer 8 ile 10 arasında olur ve yaklaşık bir ayna, düşük değer ise 2 ile 3 arasında olur ve yaklaşık payetli kıyafetler olur. 3 ile 7 değerleri önerilir. Yüksek değerler, noktalı ışık kaynaklarını yansıtır. | 
| SkewAmt | VgPercentage [. Tür Paralel ise, öznitelik çarpıklık miktarını belirler. 0 ile 100 arasında değişir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| SkewAngle | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Tür Paralel ise, öznitelik dengesizlik derecesini belirler. Varsayılan değer "-45"tir. | 
| Beneklilik | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Olayın yansıtılan ışığa oranı. 1,0'dan küçük değerler normaldir, ancak birden yüksek değerler ilginç efektler oluşturabilir. | 
| Tür | VgExtrusionType. Değerler şunlardır: Paralel (varsayılan)Perspektif
 | 
| Bakış açısı | Vector3D. Sahnenin görüntülendiği nokta. | 
| ViewpointOrigin | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Görünüm noktasının kaynağını şekil sınırlama kutusu içinde konumlandırmak için 0,5 ile -0,5 arası değerlere sahip olabilir. | 

### Dolgu öğesi

Düz bir renkten daha karmaşık dolgular için bir yolun nasıl doldurulması gerektiğini açıklar.

              **Öznitelikleri**

| AlignShape | VgTriState [. Resmi şekille hizalayın. False ise, görüntüyü pencereyle hizalayın.](msdn-online-vml-vgtristate.html) | ||||||||
| Açı | [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html). Gradyanın gittiği açı. 0 derece, soldan sağa yatay eksen boyuncadır. | ||||||||
| Yüz | VgAspectType. ImageSize özniteliği, görüntünün yönünü korumak için ayarlanır. Değerler şunlardır:
 
 | ||||||||
| Renk | [IVgColor](msdn-online-vml-ivgcolor.html)Ana dolgu rengi. Şekildeki FillColor özniteliğiyle aynı. | ||||||||
| Renk2 | [IVgColor](msdn-online-vml-ivgcolor.html). Resim türü Desen veya gradyan dolgu olduğunda dolgunun ikincil rengi. | ||||||||
| Renk | [IVgGradientColorArray](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Gradyandaki ara renkler ve gradyan boyunca göreli konumları( örneğin, "30% kırmızı, 70% mavi, 90% yeşil". Birincil renk (Şekildeki Color özniteliği) 0% ve ikincil renk (Color2 özniteliği) 100%. | ||||||||
| Odak | VgSignedPercentage [. Doğrusal gradyan dolgu için odak noktası. Değerler -100 +100'e geçer.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | ||||||||
| FocusPosition | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Radyal gradyanlar için en içteki dikdörtgenin konumu. Vektör, şeklin genişliğinin ve yüksekliğinin bir bölümüdür (0,0 - 1,0). | ||||||||
| Odaklama | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html)Radyal gradyanlar için en içteki dikdörtgenin boyutu. Vektör, şeklin genişliğinin ve yüksekliğinin bir kesirdir (0,0 - 1,0). | ||||||||
| Yöntem | VgSigmaType. Değerler şunlardır: Hiç kimseDoğrusalSigmaHerhangi
 Varsayılan değer Sigma'dır. | ||||||||
| Üzerinde | VgTriState [. Dolgu ekranını açar. Şekildeki Fill özniteliğiyle aynı.](msdn-online-vml-vgtristate.html) | ||||||||
| Opak -lık | VgFraction [. Dolgunun opaklığı.](msdn-online-vml-vgfraction-data-type.html) | ||||||||
| Opaklık2 | VgFraction [. Gradyanlar için ikincil opaklık.](msdn-online-vml-vgfraction-data-type.html) | ||||||||
| Köken | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Görüntünün kaynağı olarak ele alınan görüntünün sol üst köşesine göre işaret edin. Varsayılan, görüntünün merkezidir. Vektör, görüntünün genişliğinin ve yüksekliğinin bir bölümüdür (0,0 ile 1,0 arasında). | ||||||||
| Konum | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Resmin kaynağını konumlandırmak için şeklin başvuru dikdörtgeninin üzerine gelin. Varsayılan, kapsayıcı dikdörtgeninin merkezidir. Vektör, görüntünün genişliğinin ve yüksekliğinin bir bölümüdür (0,0 - 1,0). | ||||||||
| Boyut | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Görüntünün boyutu. Varsayılan, görüntünün piksel boyutudur. Mutlak koordinatlar veya yüzde cinsinden belirtilebilir. | ||||||||
| Src | dize [. Görüntü ve desen dolguları için yüklenecek görüntünün URL'si. Bir resmin görünmesi için bu öznitelik her zaman mevcut olmalı ve geçerli görüntü verilerine işaret etmelidir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | ||||||||
| Tür | VgFillType. Aşağıdaki türlerden biri olabilir: Arka planÇerçeveGradyanGradyan MerkeziGradyanDrasalGradyanTitleGradientUnscaledDesenKatıKiremit
 | 

### Grup öğesi

Grup, birim olarak konumlandırılıp dönüştürülebilen tek tek şekillerden oluşan bir koleksiyondur.

| Öznitelik | Açıklama | 
|---|---|
| Madde | [IVgShape](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Şekil dizisinde belirtilen öğe. | 
| Uzunluk | tamsayı [. Bu gruptaki şekil sayısı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 

### Imagedata öğesi

Şeklin üzerinde işlenecek resmi açıklar.

| Öznitelik | Açıklama | 
|---|---|
| İki Düzeyli | VgTriState [. Resmi yalnızca iki renkte (genellikle siyah beyaz) görüntüleyin.](msdn-online-vml-vgtristate.html) | 
| BlackLevel | VgFraction [. Ayarın, siyahların gerçek siyahlar olarak görünmesi ve diğer tüm renklerin siyahın üzerindeki gölgeler olarak görünmesi için ayarı sağlar.](msdn-online-vml-vgfraction-data-type.html) | 
| Chromakey | [IVgColor](msdn-online-vml-ivgcolor.html). Resmin saydam rengi. | 
| CropBottom | VgNumber [. Resmin alt kısmından, resim boyutunun yüzdesi olarak ifade edilen kırpma uzaklığı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| CropLeft | VgNumber [. Resmin sol kenarından resim boyutunun kesri olarak ifade edilen kırpma uzaklığı (0,0 ile 1,0 arası). Ancak , "out-cropping" desteklenir ve bu nedenle 0'dan küçük ve 1'den büyük değerler desteklenir; Örneğin, -5, 20, resmin bir tarafında 4/5 olan sınırları 25 kat fazla kırpabilir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Kırpma Hakkı | VgNumber [. Resim boyutunun yüzdesi olarak ifade edilen resmin sağından kırpma uzaklığı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| KırpmaTopu | VgNumber [. Resim boyutunun yüzdesi olarak ifade edilen resmin üstünden kırpma uzaklığı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| EmbossColor | [IVgColor](msdn-online-vml-ivgcolor.html). Bu, kabarmış resim efekti oluşturmak için gölge renginin yüzdesine ayarlanır. | 
| Kazanç | [VgPositiveNumber](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Tüm renklerin yoğunluğunu ayarlar. Esasen beyazların ne kadar parlak olacağını belirler. 0 ile 32767 arasında değişir. | 
| Gama | VgFraction [. Gama düzeltmesi. Bunu artırmak, bir görüntüye daha fazla karşıtlık sağlar.](msdn-online-vml-vgfraction-data-type.html) | 
| Gri Tonlamalı | VgTriState [. Resmi gri tonlamalı renklerde görüntüleme.](msdn-online-vml-vgtristate.html) | 
| Src | dize [. Görüntü ve desen dolguları için yüklenecek görüntünün URL'si. Bir resmin görünmesi için bu öznitelik her zaman mevcut olmalı ve geçerli görüntü verilerine işaret etmelidir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 

### Path öğesi

Zengin bir "kalem hareketi" komutları kümesi içeren bir dize kullanarak şekli oluşturan yolu tanımlar.

| Limuzin | [IVgVector2D](msdn-online-vml-ivgvector2d-data-type.html). Şeklin esnetildiği noktayı tanımlar; Örneğin, zürafa şekli için, limuzin noktası boynun üzerinde olacaktır, böylece şekil yeniden boyutlandırıldığında boyun esner ve şeklin geri kalanı boyutlarını korur. | ||||||||||||||||||||||||||||||||||||||||
| TextBoxRect | [IVgFixedRectangleArray](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Metnin nereye gitmesi gerektiğini tanımlayan dikdörtgenleri içeren dizi. | ||||||||||||||||||||||||||||||||||||||||
| V | dize [. Path etiketindeki v özniteliğiyle eşleşir. Yolun Path özniteliğine veya öğesine karşılık geldiğini unutmayın.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | ||||||||||||||||||||||||||||||||||||||||
| Değer | dize [. Yolu tanımlayan komutların metin gösterimi. X veya y koordinat değerleri, "@#" biçimindeki bir formüle başvuru olabilir; burada # formülün sıra numarasıdır; örneğin, "@2". Bu öznitelik dizesi, aşağıdakiler de dahil olmak üzere zengin bir komut kümesinden oluşur: ](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model)
 
 | 

### Gölge öğesi

Bir şekil üzerindeki gölge efektini açıklar.

| Renk | [IVgColor](msdn-online-vml-ivgcolor.html). Birincil gölgenin rengi. Varsayılan: RGB(128.128.128) | 
| Renk2 | [IVgColor](msdn-online-vml-ivgcolor.html). İkinci gölgenin rengi veya kabarık veya oyulmuş bir gölgede vurgulama. Varsayılan değer RGB'dir (203.203.203). | 
| Matris | [IvgSkewMatrix](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). "sxx,sxy,syx,syy,px,py" [s=scale, p=perspective] biçiminde bir perspektif dönüştürme matrisi. s öğeleri, gölgenin şekle göre nasıl ölçeklendirileceğini belirtir ve p öğeleri gölgenin şekle göre nasıl eğrileceğini belirtir. Örneğin, aşağıdaki matris şekli 2 kat yeniden boyutlandırır ve her yönde 4 kat çarpıtır:"2,2,2,2,4,4" Bu matris yalnızca gölgenin türü perspektif olarak ayarlandıysa kullanılır. | 
| Gizlen -miş | VgTriState [. Şeklin üzerinde dolgu yoksa gölge ile görülebilir. Varsayılan değer False'tur.](msdn-online-vml-vgtristate.html) | 
| Ofset | IVgSkewOffset [. Şeklin konumundan x,y uzaklığı miktarı. Varsayılan değer "2pt,2pt"dir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Uzaklık2 | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Şeklin konumundan x,y saniye uzaklığı miktarı. Değerler mutlak bir ölçü veya şeklin kesirli değeridir (-0,5 - +0,5). | 
| Üzerinde | VgTriState [. Gölgenin görüntüsünü açar ve kapatır.](msdn-online-vml-vgtristate.html) | 
| Opak -lık | VgFraction [. Gölge efektinin opaklığı.](msdn-online-vml-vgfraction-data-type.html) | 
| Köken | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html)Şeklin -0,5 ile +0,5 arasında kesirli değerleri çifti. | 
| Tür | VgShadowType [. Değerler şunlardır: ](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model)Tek (varsayılan)ÇiftPerspektifShapeRelativeDrawingRelativeKabartma
 | 

### Eğme öğesi

Bir şekil üzerinde perspektif eğme efektini açıklar. Eğriltme, görüntü verilerine değil vektör grafiği verilerine uygulanır.

| Öznitelik | Açıklama | 
|---|---|
| Matris | [IVgSkewMatrix](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). "sxx,sxy,syx,syy,px,py" [ s=scale, p=perspective] biçiminde bir perspektif dönüştürme matrisi. Uzaklık mutlak birimlerdeyse, px,py emu ^ -1 birimlerindedir; aksi takdirde, şekil boyutunun ters kesirleridir. | 
| Ofset | ivgSkewOffset [. Şeklin konumundan x,y uzaklığı miktarı. Varsayılan değer "2pt,2pt"dir.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Üzerinde | VgTriState [. Eğriltme ekranını açar veya kapatır.](msdn-online-vml-vgtristate.html) | 
| Köken | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Şeklin -0,5 ile +0,5 arasında kesirli değer çifti. | 

### Stroke öğesi

Düz renkli düz çizginin ötesinde bir şey isteniyorsa yolun nasıl çizildiği açıklanır.

| Renk | VgTriState [. Çizginin rengi. Shape'daki StrokeColor özniteliğiyle aynı ancak geçersiz kılar.](msdn-online-vml-vgtristate.html) | ||||||||||||||
| Renk2 | [IVgColor](msdn-online-vml-ivgcolor.html). İkincil renk. FillType Desen olduğunda kullanılır. | ||||||||||||||
| DashStyle | VgLineDashStyle . Tire stili biçimi. Belirli bir değer veya kullanıcı tanımlı tire desenli bir sayı dizisi olabilir. Değerler şunlardır: Düz (varsayılan)ShortDashShortDotShortDashDotShortDashDotDotNoktaAtmakDashDotLongDashLongDashDotLongDashDotDot
 | ||||||||||||||
| EndArrow | VgArrowheadStyle. Satırın sonu için ok ucu. Değerler şunlardır:Yok (varsayılan)BlokKlasikElmasOvalAçıkChevronÇift Köşeli Çift Ayraç
 | ||||||||||||||
| EndArrowLength | VgArrowHeadLength. Çizginin sonu için ok ucu uzunluğu. Değerler şunlardır:KısaOrta (varsayılan)Uzun
 | ||||||||||||||
| EndArrowWidth | VgArrowheadWidth. Çizginin sonu için ok ucu genişliği. Değerler şunlardır:DarOrta (varsayılan)Geniş
 | ||||||||||||||
| EndCap | VgLineEndCapStyle . Değerler şunlardır: DüzKareYuvarlak
 | ||||||||||||||
| FillType | VgLineFillType. Değerler şunlardır:Düz (varsayılan)KiremitDesenÇerçeve
 | ||||||||||||||
| ImageAlignShape | VgTriState [. Resmi şekille hizalayın. False ise, görüntüyü pencereyle hizalayın.](msdn-online-vml-vgtristate.html) | ||||||||||||||
| ImageAspect | VgAspectType. ImageSize özniteliği, görüntünün yönünü korumak için ayarlanır. Değerler şunlardır:
 
 | ||||||||||||||
| ImageSize | [Vector2D](msdn-online-vml-ivgvector2d-data-type.html). Fırçanın oluşturulacağı görüntünün boyutu. Varsayılan, görüntünün boyutudur. | ||||||||||||||
| JoinStyle | VgLineJoinStyle . Değerler şunlardır: Yuvarlak (yuvarlatılmış eklem)Eğimli (eğimli eklem)Sici (sicim eklem)
 | ||||||||||||||
| LineStyle | VgLineStyle . Değerler şunlardır: TekThinThin (1:1:1)ThinThick (1:1:2)ThickThin (2:1:1)ThickBetweenThin (1:1:2:1:1)
 | ||||||||||||||
| MiterLimit | [Uzunluğu](msdn-online-vml-vglength.html). Bir eklemin iç noktası ile dış noktası arasındaki maksimum uzaklık. Bu sayı, çizgi kalınlığının bir katıdır. 0 ile 32.767 arasında değişir. | ||||||||||||||
| Üzerinde | VgTriState [. Çizginin görüntüsünü açar ve kapatır. Şekil'deki Stroke özniteliğiyle aynı ancak geçersiz kılar.](msdn-online-vml-vgtristate.html) | ||||||||||||||
| Opak -lık | VgFraction [. Vuruşun opaklığı.](msdn-online-vml-vgfraction-data-type.html) | ||||||||||||||
| Src | Dizgi. Görüntü ve desen dolguları için yüklenecek görüntünün URL'si. Bir resmin görünmesi için bu öznitelik her zaman mevcut olmalı ve geçerli görüntü verilerine işaret etmelidir. | ||||||||||||||
| StartArrow | VgArrowheadStyle. Satırın başlangıcı için ok ucu. Değerler şunlardır:Yok (varsayılan)BlokKlasikElmasOvalAçıkChevronÇift Köşeli Çift Ayraç
 | ||||||||||||||
| StartArrowLength | VgArrowHeadLength. Satırın başlangıcı için ok ucu uzunluğu. Değerler şunlardır: KısaOrta (varsayılan)Uzun
 | ||||||||||||||
| StartArrowWidth | VgArrowheadWidth. Satırın başlangıcı için ok ucu genişliği. Değerler şunlardır: Dar Orta (varsayılan) Geniş
 | ||||||||||||||
| Ağırlık | [VgLength](msdn-online-vml-vglength.html). Çizgi genişliği. 0 ile 1584 arasında değişir.
               
 
 | 

### TextPath öğesi

Sağlanan metin verilerini, yazı tipini ve stilleri temel alan bir vektör yolunu açıklar. Metin yolu, sağlanırsa **Path** öğesine uyacak şekilde çarpıtılır.

## VML Nesne Modelinde Kullanılan Veri Türleri

Aşağıdaki veri türleri VML Nesne Modeli tarafından kullanılır.

- çift 
- 
              [Sabit](https://learn.microsoft.com/tr-tr/windows)
- tamsayı 
- 
              [IVgAdjustments](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgColor](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgEquation](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgFixedRectangle](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgFixedRectangleArray](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgFormula](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgFormulas](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgGradientColorArray](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgPoint](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgSkewMatrix](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgSkewOffset](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgVector2D](https://learn.microsoft.com/tr-tr/windows)
- 
              [IVgVector3D](https://learn.microsoft.com/tr-tr/windows)
- 
              [Uzunluğu](https://learn.microsoft.com/tr-tr/windows)
- 
              [Ölçü](https://learn.microsoft.com/tr-tr/windows)
- dize 
- 
              [VgBlackWhiteMode](https://learn.microsoft.com/tr-tr/windows)
- 
              [VgFraction](https://learn.microsoft.com/tr-tr/windows)
- 
              [VgTriState](https://learn.microsoft.com/tr-tr/windows)

              **Çift veri türü**

-infinity ile sonsuz arasında bir çift duyarlıklı tamsayı.

              **Sabit veri türü**

-32.766.0 ile 32.766.0 arasında değişen kayan nokta sayısı.

              **Tamsayı veri türü**

-infinity ile sonsuz arasında bir aralık içeren tamsayı.

              **IVgAdjustments veri türü**

Şeklin boyutlarını değiştirmek için kullanılabilecek şekildeki ayarlamaların koleksiyonu. Ayarlamalar geçici yer tutucular olarak veya herhangi bir nedenle değişkenleri kullanmanız için kullanılabilir. Koleksiyonda yalnızca 8 ayarlama vardır.

| Öznitelik | Açıklama | 
|---|---|
| Var | [IVgTriState](msdn-online-vml-vgtristate.html). Belirtilen ayarlamanın mevcut olup olmadığını belirler. Bir dizinin kullanılması gerektiğini unutmayın; yani, var( öğe ) bir öğenin varlığını almak için kullanılmalıdır. | 
| Madde | uzun [. 0'dan 7'ye dizine alınan ayarlama dizisi. Ayarlamaların seyrek olarak belirtilebileceğini unutmayın; yani ara dizi değerleri her zaman doldurulamayabilir. Örneğin, öğe 1, 3 ve 5 öğe(0), öğe(2) ve öğe(4) belirtilen 3 uzunluğunda değerlere sahip olabilir. Bir öğenin var olup olmadığını görmek için Exists özniteliğini kullanın.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Uzunluk | tamsayı [. Ayarlama sayısı. 8'den büyük olamaz.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Değer | dize [. Her sayı arasında virgül bulunan sayısal değerlerin metin gösterimi.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 

              **IVgColor**

Bir renk belirtir.

              **IVgEquation**

Formüller için kullanılan denklemler.

| İşlem | VgEquationOperationTypeParametrelerde gerçekleştirilecek işlemin adı. Denklemde aşağıdaki işlemler kullanılabilir:
 
 | ||||||||||||||||||||||||||||||||||||||
| Param1 | tamsayı . İlk parametre. | ||||||||||||||||||||||||||||||||||||||
| Paramtype1 | VgFormulaParamType . İlk parametrenin türü. Aşağıdaki değerler desteklenir: 
 
 | ||||||||||||||||||||||||||||||||||||||
| Param2 | tamsayı . İkinci parametre. | ||||||||||||||||||||||||||||||||||||||
| Paramtype2 | VgFormulaParamType2 parametresinin türü. | ||||||||||||||||||||||||||||||||||||||
| Val | tamsayı . Sonuç. | ||||||||||||||||||||||||||||||||||||||
| Valtype2 | VgFormulaParamType . Sonucun türü. | 

              **IVgFixedRectangle**

Sabit bir dikdörtgen belirtir.

| Öznitelik | Açıklama | 
|---|---|
| Değer | dize [. Yolu belirten metin değeri.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Sol | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Dikdörtgenin en sol koordinatı. | 
| Sayfanın Üstü | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Dikdörtgenin en üst koordinatı. | 
| Sağ | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Dikdörtgenin en sağ koordinatı. | 
| Dip | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Dikdörtgenin en alttaki koordinatı. | 

              **IVgFixedRectangleArray**

Sabit dikdörtgen dizisi.

| Öznitelik | Açıklama | 
|---|---|
| Değer | dize [. Dizinin metin gösterimi.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Uzunluk | tamsayı [. Bu dizideki dikdörtgenlerin sayısı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Madde | [IVgFixedRectangle](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Belirtilen dizindeki dikdörtgen nesnesi. | 

              **IVgFormula** veri türü

Bir şeklin yolunu değiştirebilen veya diğer hesaplama amaçları için kullanılabilen formüllerin tanımları. Formüller, şeklin **Adj** özniteliğini temel alarak değişebilir. Formüller diğer formüllere de başvurabilir.

| Öznitelik | Açıklama | 
|---|---|
| Eqn | [IVgEquation](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Her formül, ifadenin değerlendirmesinin sonucu olarak tek bir değer tanımlar. İfade bu öznitelik tarafından tanımlanır ve bir işlemin genel biçimine ve ardından üç bağımsız değişkene sahiptir. Bu, ayarlama değerleri (örneğin, #2), önceki formüllerin sonuçları (örneğin, @2), sabit sayılar veya önceden tanımlanmış değerler olabilir. | 

              **IVgFormulas veri türü**

Formül nesneleri koleksiyonu.

| Öznitelik | Açıklama | 
|---|---|
| Uzunluk | tamsayı [. Koleksiyondaki formül nesnelerinin sayısı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Madde | [IVgFormula](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Belirli bir formül. Formül dizisinin, şekil türüne göre devralınabileceğini unutmayın. | 

              **IVgGradientColorArray**

Gradyan (karıştırılmış renk aralığı) tanımlayan bir renk dizisi.

| Öznitelik | Açıklama | 
|---|---|
| Değer | dize [. Renk dizisini belirtir; örneğin, "kırmızı .2; yeşil .4; siyah .7"](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Uzunluk | tamsayı [. Dizideki renk sayısı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 

              **IVgPoints veri türü**

Şekli tanımlayan nokta dizisi.

| Öznitelik | Açıklama | 
|---|---|
| Değer | dize [. Dizinin metin gösterimi.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Uzunluk | tamsayı [. Bu dizideki nokta sayısı.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | 
| Madde | [IVgVector2D](msdn-online-vml-ivgvector2d-data-type.html). Belirtilen dizindeki nokta. | 

              **IVgSkewMatrix veri türü**

Şekilleri eğmek için kullanılan matris, "*sxx,sxy,syx,syy,px,py* " [*s* =ölçek, *p* =perspektif] biçiminde bir perspektif dönüştürme matrisi. Uzaklık mutlak birimlerdeyse, *px,py* emu ^-1 birimlerindedir; aksi takdirde, şekil boyutunun ters kesirleridir.

| Öznitelik | Açıklama | 
|---|---|
| XtoX | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 
| YtoX | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 
| XtoY | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 
| YtoY | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 
| PerspectiveX | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 
| Perspektif | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). | 

              **IVgSkewOffset**

Dengesizlik uzaklığını belirtir.

| Öznitelik | Açıklama | ||||||
|---|---|---|---|---|---|---|---|
| Değer | dize [. Kaydırmanın metin gösterimi.](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model) | ||||||
| X | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). X bileşeni. Yüzde veya ölçü. Birim yoksa, ShapeRelative türü örtülür; aksi takdirde Mutlak tür örtülüdür. | ||||||
| Y | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Y bileşeni. | ||||||
| Tür | VgSkewTransformType . Dönüştürme türünü belirtir. Geçerli değerler, -infinity ile sonsuzluk arasında değişen tamsayı noktalarıdır. 
 
 | 

              **IVgVector2D veri türü**

İki **Çift** sayıdan oluşan iki boyutlu bir vektör belirtir.

| Öznitelik | Açıklama | 
|---|---|
| Değer | dize . Her iki vektör numarasının da boşlukla ayrılmış metin gösterimi. | 
| X | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Bu vektörünün X bileşeni. | 
| Y | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Bu vektörünün Y bileşeni. | 
| Tür | VgVectorType. Bu vektör için beklenen birimler. Değerler şunlardır:ÖlçmekUzunlukAngleInDegreesKesirSayı Yüzdesi Tamsayısı
 | 

              **IVgVector3D veri türü**

Üç **Çift** sayıdan oluşan üç boyutlu bir vektör belirtir.

| Değer | dize . Boşlukla ayrılmış üç vektör numarasının metin gösterimi. | 
| X | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Bu vektörünün X bileşeni. | 
| Y | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Bu vektörünün Y bileşeni. | 
| Z | [Double](msdn-online-vector-markup-language-object-model-reference.html#data-types-used-in-the-vml-object-model). Bu vektörünün Z bileşeni. | 
| Tür | VgVectorType. Bu vektör için beklenen birimler. Değerler şunlardır:ÖlçmekUzunlukAngleInDegreesKesirSayıYüzdeTam sayı
 | 

              **Uzunluk veri türü**

0 ile sonsuz arasında bir aralığa sahip kayan nokta numarası.

              **Ölçü veri türü**

-infinity'dan sonsuzluğa kayan nokta sayısı.

              **Dize veri türü**

Herhangi bir uzunluktaki karakter verileri.

              **VgBlackWhiteMode**

Siyah beyaz için işleme modu. Olası değerler şunlardır:

- 
              **Renk**
- Otomatik
- Gri Tonlamalı
- LightGrayScale
- 
              **InverseGray**
- 
              **GrayOutline**
- 
              **BlackTextAndLines**
- 
              **HighContrast**
- siyah
- beyaz
- 
              **Çizilmemiş**

              **VgFraction veri türü**

0,0 ile 1,0 arasında değişen kayan nokta sayısı. Kesirler de yüzde olarak belirtilebilir; örneğin, "50%".

VgTriState veri türü

Üç durumdan biri olabilecek değerler için kullanılan numaralandırma:

- true
- 
              **FALSE**
- 
              **KARMA**

---

## web workshop ::  how to use vml on web pages ::  ::  background :: element
`web-workshop---how-to-use-vml-on-web-pages-----background--element.md`

					

					

Bu konu başlığında, VML'de sağlanan `<background>` öğesini kullanarak web sayfasının arka planını nasıl özelleştirebileceğinizi göstereceğiz.

              [Kullanma  <fill>](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html) konusunda öğrendiğiniz gibi, şeklin nasıl doldurulduğunu açıklamak için 

`<fill>` alt öğesini `<shape>`, `<shapetype>`veya önceden tanımlanmış herhangi bir şekil öğesinin içine yerleştirebilirsiniz.Benzer şekilde, web sayfasının arka planının nasıl doldurulduğunu açıklamak için `<fill>` alt öğesini `<background>` öğesinin içine yerleştirebilirsiniz. Daha sonra dolgu efektini özelleştirmek için `<fill>` alt öğesinin özellik özniteliklerini kullanabilirsiniz; örneğin, [gradyan dolgu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html), [desen dolgusu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html)veya [resim dolgusu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html).

Örneğin, gradyan dolgulu bir arka plan çizmek için Web sayfanızın `<BODY>` bölgesine aşağıdaki satırları yazabilirsiniz:

```
<v:background fillcolor="red">
<v:fill type="gradient"/>
</v:background>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858389).

---

## web workshop ::  how to use vml on web pages ::  ::  fill :: element
`web-workshop---how-to-use-vml-on-web-pages-----fill--element.md`

					

					

Not alınız

Öğrendiğiniz gibi, şekli doldurmak için kullanılan rengi belirtmek için önceden tanımlanmış bir şekil öğesinin **fillcolor** özellik özniteliğini (örneğin, `<oval>` , `<line>`, `<polyline>`, `<curve>`, `<rect>`, `<roundrect>`, `<arc>`) kullanabilirsiniz. Bu konuda, daha gelişmiş efektlerle dolu bir şeklin nasıl çizileceğini göstereceğiz.

şeklin nasıl doldurulduğunu açıklamak için `<fill>` alt öğesini `<shape>`veya `<shapetype>`içine ya da önceden tanımlanmış herhangi bir şekil öğesinin içine yerleştirebilirsiniz. Daha sonra dolgu efektini özelleştirmek için `<fill>` alt öğesinin özellik özniteliklerini kullanabilirsiniz; örneğin, [gradyan dolgu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html#gradient-fill), [desen dolgusu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html#pattern-fill)[resim dolgusu](web-workshop---how-to-use-vml-on-web-pages-----fill--element.html#picture-fill).

Bu konuda:

## Gradyan Dolgu

Gradyan dolgulu bir şekil çizmek için, `<fill>` alt öğesinin **türü** özellik özniteliğini "gradyan" veya "gradientRadial" olarak ayarlayabilir ve ardından `<fill>` alt öğesinin **yöntem**, **color2**, **odak**ve **açı**gibi diğer özellik özniteliklerini belirtebilirsiniz.

              **Örnekleri:**

Yatay olarak gradyan dolgulu bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi **tür** özellik özniteliğini "gradyan" olarak ayarlayabilirsiniz:

              ![horizontal1.gif (3055 bayt)](images/horizontal1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill type="gradient" />
</v:rect>
```
Şeklin **dolgu rengi** özellik özniteliğini değiştirirseniz, şekil farklı bir renkle gradyan dolgulu olur. 
              `<fill>` alt öğesinin **color2** özellik özniteliğini belirterek ikinci bir renk ekleyebilirsiniz. Örneğin, iki renkte gradyan dolgulu bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi `<fill>` alt öğesinin **color2** özellik özniteliğini belirterek ikinci bir renk ekleyebilirsiniz:

              ![horizontal2.gif (3127 bayt)](images/horizontal2.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill color2="blue" type="gradient" />
</v:rect>
```
              **yöntemi** özellik özniteliğini "doğrusal" veya "sigma" ya da "any" veya "none" olarak ayarlayabilirsiniz. Gradyanın etkisi biraz farklıdır. Ayrıca, gradyanın nasıl gittiğini değiştirmek için **açısını**,**odağı**,**fokus boyutunu**veya **fokuspozisyonu** özellik özniteliğini kullanabilirsiniz.

              **Örnekleri:**

Dikey olarak gradyan dolgulu bir şekil oluşturmak için angle özelliği özniteliğini aşağıdaki VML gösteriminde gösterildiği gibi angle="-90" olarak ayarlayabilirsiniz:

              ![vertical1.gif (3836 bayt)](images/vertical1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill method="linear sigma" angle="-90"
type="gradient" />
</v:rect>
```
Çapraz yukarı hareketten gradyan dolgulu bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi **açı** özellik özniteliğini angle="-135" olarak ayarlayabilirsiniz:

              ![dialgonalup1.gif (5816 bayt)](images/dialgonalup1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill method="linear sigma" angle="-135"
type="gradient" />
</v:rect>
```
Aşağı doğru hareket eden çaprazdan gradyan dolgulu bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi **açı** özellik özniteliğini angle="-45" olarak ayarlayabilirsiniz:

              ![diagonaldown1.gif (5753 bayt)](images/diagonaldown1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill method="linear sigma" angle="-45"
type="gradient" />
</v:rect>
```
Merkezden gradyan dolgulu bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi `angle="-45" focus="100%" focusposition=".5, .5" focussize="0, 0" type="gradientRadial"`belirtebilirsiniz:

              ![fromcenter1.gif (4598 bayt)](images/fromcenter1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill method="linear sigma" angle="-45"
focus="100%" focusposition=".5,.5" focussize="0,0"
type="gradientRadial" />
</v:rect>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Desen Dolgusu

Desen dolgulu bir şekil çizmek için, `<fill>` alt öğesinin **türü** özellik özniteliğini "pattern" olarak ayarlayabilir ve ardından `<fill>` alt öğesinin **src** ve **color2**gibi diğer özellik özniteliklerini belirtebilirsiniz.

              **Örnekleri:**

Desen görüntüsüyle dolu bir şekil oluşturmak için, **türü** özellik özniteliğini "pattern" olarak belirtebilir ve aşağıdaki VML gösteriminde gösterildiği gibi **src** özellik özniteliğini desen görüntüsü dosyasının konumuna işaret edebilirsiniz:

              ![pattern1.gif (872 bayt)](images/pattern1.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="red">
<v:fill type="pattern" src="image1.gif"/>
</v:rect>
```
              **src** özellik özniteliğini farklı bir desen dosyasına işaret ederseniz, farklı bir desenle doldurulmuş bir şekil oluşturabilirsiniz. Ayrıca, aşağıdaki VML gösteriminde gösterildiği gibi **dolgu rengi** veya **color2** özellik özniteliği için farklı bir değer belirterek rengi değiştirebilirsiniz:

              ![pattern2.gif (831 bayt)](images/pattern2.gif) 

              

```
<v:rect style='width:120pt;height:80pt' fillcolor="white">
<v:fill type="pattern" src="image2.gif"
color2="blue" />
</v:rect>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## Resim Dolgusu

Resimle doldurulmuş bir şekil çizmek için, `<fill>` alt öğesinin **türü** özellik özniteliğini "frame" olarak ayarlayabilir ve ardından `<fill>` alt öğesinin **src** ve **color2**gibi diğer özellik özniteliklerini belirtebilirsiniz.

              **Örnekleri:**

Resim dosyasıyla dolu bir şekil oluşturmak için, **type** özellik özniteliğini "frame" olarak belirtebilir ve ardından aşağıdaki VML gösteriminde gösterildiği gibi **src** özellik özniteliğini resim dosyasının konumuna işaret edebilirsiniz:

              ![picture1.gif (8496 bayt)](images/picture1.gif) 

              

```
<v:oval style='width:120pt;height:90pt' strokecolor="red"
strokeweight="2.5pt">
<v:fill type="frame" src="image1.jpg" />
</v:oval>
```
              **src** özellik özniteliğini başka bir dosyaya işaret ederek farklı bir resimle doldurulmuş bir şekli kolayca oluşturabilirsiniz.

Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858394).

---

## web workshop ::  how to use vml on web pages ::  ::  formulas :: element
`web-workshop---how-to-use-vml-on-web-pages-----formulas--element.md`

					

					

Bu konuda, bir şekil için ayarlanabilir yol tanımlamak üzere `<formulas>` alt öğesinin nasıl kullanılacağını göstereceğiz.

Şeklin yolunu değiştirebilecek formülleri tanımlamak için <formüllerini `<shape>` veya `<shapetype>` içine> alt öğesiyle yerleştirebilirsiniz. 
              `<formulas>` alt öğesinin içinde, bir **f** alt öğesi bir formülü tanımlar, böylece bir değer bu formüle göre değerlendirilir. Örneğin, `<v:f eqn="prod 10 4 5"/>` formülü "10 x 4 / 5" ile eşdeğer bir değer tanımlar.

Bir`<formulas>` alt öğesinin içine birçok **f** alt öğe yerleştirebilirsiniz. Formüller, aynı `<formulas>` alt öğesindeki diğer formüllerde daha önce tanımlanan değerlere başvurabilir. İlk formülde tanımlanan değer @0 olarak adlandırılabilir, ikinci formülde tanımlanan değer @1 olarak adlandırılabilir ve bu şekilde devam edebilir.

Ayrıca, `<shape>` öğesinin **adj** özellik özniteliğini belirtebilirsiniz; örneğin, adj="100, 200, 150". 
              `<formulas>` öğesinin içinde, **adj** listesinde bu değerlere başvurabilirsiniz. 
              **adj** listesindeki ilk değere (100) #0, ikinci değere (200) #1 vb. başvurulabilir.

Örneğin, gülümseyen bir yüz çizmek için aşağıdaki VML gösterimini yazabilirsiniz:

              ![shape1.gif (735 bayt)](images/shape1f.gif) 

              

```
<v:shape style='width:1in;height:1in;' strokecolor="red"
strokeweight="2pt" coordsize="21600,21600" adj="17520"
path="m10800,0qx0,10800,10800,21600,21600,10800,10800,0xe
m7340,6445qx6215,7570,7340,8695,8465,7570,7340,6445xnfe
m14260,6445qx13135,7570,14260,8695,15385,7570,14260,6445xnfe
m4960@0c8853@3,12747@3,16640@0nfe">
<v:formulas>
<v:f eqn="sum 33030 0 #0"/>
<v:f eqn="prod #0 4 3"/>
<v:f eqn="prod @0 1 3"/>
<v:f eqn="sum @1 0 @2"/>
</v:formulas>
</v:shape>
```
- 
              `adj="17520"`bir değer tanımlar (= 17520). Bu değere #0 olarak başvurulabilir.
- İlk formül olan `<v:f eqn="sum 33030 0 #0"/>`değeri tanımlar (= 33030 + 0 - #0). Bu değere @0 olarak başvurulabilir.
- İkinci formül olan `<v:f eqn="prod #0 4 3"/>`değeri tanımlar (= #0 * 4 / 3). Bu değere @1 olarak başvurulabilir.
- üçüncü formül olan `<v:f eqn="prod @0 1 3"/>`değeri tanımlar (= @0 * 1 / 3). Bu değere @2 olarak başvurulabilir.
- dördüncü formül olan `<v:f eqn="sum @1 0 @2"/>`değeri tanımlar (=@1 + 0 -@2). Bu değere @3 olarak başvurulabilir.
- 
              `<path>`öğesinin içinde, şeklin ana hattını belirlemek için birinci (@0) ve dördüncü (@3) formüllerde tanımlanan değerler kullanılır.

              `adj="20000"`gibi **adj** listesini değiştirirseniz, **adj** listesine başvuran formüllerin değerleri de değiştirilir ve bu da gülümseyen yüzü aşağıdaki gibi etkiler:

              ![shape2.gif (765 bayt)](images/shape2f.gif) 

              

```
<v:shape style='width:1in;height:1in;' strokecolor="red"
strokeweight="2pt" coordsize="21600,21600" adj="20000"
path="m10800,0qx0,10800,10800,21600,21600,10800,10800,0xe
m7340,6445qx6215,7570,7340,8695,8465,7570,7340,6445xnfe
m14260,6445qx13135,7570,14260,8695,15385,7570,14260,6445xnfe
m4960@0c8853@3,12747@3,16640@0nfe">
<v:formulas>
<v:f eqn="sum 33030 0 #0"/>
<v:f eqn="prod #0 4 3"/>
<v:f eqn="prod @0 1 3"/>
<v:f eqn="sum @1 0 @2"/>
</v:formulas>
</v:shape>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858392).

---

## web workshop ::  how to use vml on web pages ::  ::  handles :: element
`web-workshop---how-to-use-vml-on-web-pages-----handles--element.md`

					

					

Bu konu başlığında, şekle metin eklemek için `<handles>` öğesinin nasıl kullanılacağını göstereceğiz.

              `<handles>` alt öğesini `<shape>` veya `<shapetype>` içine yerleştirerek şekildeki **adj** değerlerini değiştirebilecek kullanıcı arabirimi öğelerini tanımlayabilirsiniz.

Örneğin, aşağıdaki VML gösteriminde gösterildiği gibi, kullanıcıların şekli ayarlamak için sürükleyebileceği bir ayarlama tutamacı (sarı kutu) sağlayabilirsiniz.

Not: Bu VML şekli Microsoft Office uygulamalarında görüntülendiğinde, şeklin manipülable olması amaçlandığında tutamaçlar kullanılabilir.

              ![shape1.gif (564 bayt)](images/shape1h.gif) 

              

```
<v:shape style='width:90pt;height:54pt;'strokecolor="red"
strokeweight="2pt" coordsize="21600,21600" adj="16200,5400"
path="m@0,0l@0@1,0@1,0@2@0@2@0,21600,21600,10800xe">
<v:formulas>
<v:f eqn="val #0"/>
<v:f eqn="val #1"/>
<v:f eqn="sum height 0 #1"/>
<v:f eqn="sum 10800 0 #1"/>
<v:f eqn="sum width 0 #0"/>
<v:f eqn="prod @4 @3 10800"/>
<v:f eqn="sum width 0 @5"/>
</v:formulas>
<v:handles>
<v:h position="#0,#1" xrange="0,21600" yrange="0,10800"/>
</v:handles>
</v:shape>
```
Önceki VML gösterimi ile aşağıdaki arasındaki tek farkın **adj** değeri olduğuna dikkat edin.

              ![shape2.gif (1361 bayt)](images/shape2h.gif) 

              

```
<v:shape style='width:90pt;height:54pt;'strokecolor="red"
strokeweight="2pt" coordsize="21600,21600" adj="11304,6600"
path="m@0,0l@0@1,0@1,0@2@0@2@0,21600,21600,10800xe">
<v:formulas>
<v:f eqn="val #0"/>
<v:f eqn="val #1"/>
<v:f eqn="sum height 0 #1"/>
<v:f eqn="sum 10800 0 #1"/>
<v:f eqn="sum width 0 #0"/>
<v:f eqn="prod @4 @3 10800"/>
<v:f eqn="sum width 0 @5"/>
</v:formulas>
<v:handles>
<v:h position="#0,#1" xrange="0,21600" yrange="0,10800"/>
</v:handles>
</v:shape>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858393).

---

## web workshop ::  how to use vml on web pages ::  ::  image :: element
`web-workshop---how-to-use-vml-on-web-pages-----image--element.md`

					

					

              `<image>` kullanma

Bu konuda, çeşitli özel efektlere sahip resimleri görüntülemek için `<image>` öğesinin nasıl kullanılacağını göstereceğiz.

Dış kaynaktan yüklenen bir resmi görüntülemek istiyorsanız, genellikle HTML'de sağlanan `<img>` öğesini kullanır ve ardından **src** özellik özniteliğini görüntü dosyasının konumuna işaret edersiniz.

Alternatif olarak, VML'de sağlanan `<image>` öğesini kullanabilirsiniz. 
              `<image>` öğesini kullandığınızda, yalnızca bir görüntü dosyası oluşturabilir ve ardından `<image>` öğesinin özellik özniteliklerini değiştirerek görüntüyü farklı şekilde görüntüleyebilirsiniz. Ayrıca, `<image>` öğesi, HTML'in `<img>` öğesini sadece kullanmanın ötesinde, [kırpma](web-workshop---how-to-use-vml-on-web-pages-----image--element.html#crop), [karşıtlık](web-workshop---how-to-use-vml-on-web-pages-----image--element.html#contrast), [parlaklık](web-workshop---how-to-use-vml-on-web-pages-----image--element.html#brightness), [gama](web-workshop---how-to-use-vml-on-web-pages-----image--element.html#gamma)ve [gri tonlama](web-workshop---how-to-use-vml-on-web-pages-----image--element.html#grayscale)gibi birkaç özel efekt sağlar.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## ekin

Aynı görüntü dosyasından kırpılan farklı resimleri görüntülemek için `<image>` öğesinin **cropbottom**, **croptop**, **cropleft**ve **cropright** özellik özniteliklerini kullanabilirsiniz.

Bu kırpma özniteliklerinin değeri, resmin kenarından kesme yüzdesini temsil eder. Değer 0 ile 1 arasında herhangi bir sayı olabilir. Varsayılan olarak değer 0 olarak ayarlanır ve kenardan kırpma yapılmaz. 0,1 değeri kenardan yüzde 10 kırpmayı gösterir, 0,15 değeri kenardan yüzde 15 kırpmayı gösterir vb.

Örneğin, aynı görüntü dosyasından kırpılan beş resim görüntülemek için, aşağıdaki VML gösteriminde gösterildiği gibi `<image>` öğesini kullanabilir ve farklı kırpma değerleri belirtebilirsiniz:

              ![image1.jpg (5770 bayt)](images/image1.jpg) 

              
              ![image1-2.jpg (1969 bayt)](images/image1-2.jpg) 

              
              ![image1-3.jpg (1148 bayt)](images/image1-3.jpg) 

              
              ![image1-4.jpg (1686 bayt)](images/image1-4.jpg) 

              
              ![image1-5.jpg (1364 bayt)](images/image1-5.jpg) 

              

```
<v:image style='width:100pt;height:80pt' src="image1.jpg" />
<v:image style='width:85pt;height:64pt' src="image1.jpg"
cropbottom="0.2" cropright="0.15"/>
<v:image style='width:50pt;height:44pt' src="image1.jpg"
cropbottom="0.45" cropleft="0.5"/>
<v:image style='width:80pt;height:56pt' src="image1.jpg"
croptop="0.3" cropright="0.2"/>
<v:image style='width:70pt;height:48pt' src="image1.jpg"
croptop="0.4" cropleft="0.3"/>
```
İlk görüntü `<v:image style='width:100pt;height:80pt' src="image1.jpg" />`, kırpma değeri bulunmamakta. Bu nedenle, özgün görüntünün yüzde 100'ü 100 nokta ile 80 nokta boyutunda görüntülenir.

İkinci görüntü `<v:image style='width:85pt;height:64pt' src="image1.jpg" cropbottom="0.2" cropright="0.15"/>`'da bazı kırpma değerleri vardır. 
              `cropbottom="0.2"` resmin yüzde 20'sinin alttan kırpılacağını gösterir; `cropright="0.15"` resmin yüzde 15'inin sağ kenardan kırpılacağını gösterir. Kalan resim daha sonra 85 piksel x 64 piksel boyutunda görüntülenir.

Benzer şekilde üçüncü, dördüncü ve beşinci görüntülerde de bazı kırpma değerleri vardır. Özgün resim kırpma değerlerine göre kırpılır ve genişlik ve yükseklik değerine göre görüntülenir.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## karşıtlık

farklı karşıtlık ayarlarına sahip çeşitli resimleri görüntülemek için `<image>` öğesinin **gain** özellik özniteliğini kullanabilirsiniz.

              **gain** özellik özniteliğinin değeri herhangi bir sayı olabilir. Varsayılan olarak değer 1'dir ve özgün görüntüyle aynı karşıtlık kullanılır. 0 değeri karşıtlık olmadığını gösterir. Sayı ne kadar büyükse karşıtlık o kadar yüksektir.

Örneğin, farklı karşıtlık ayarlarına sahip beş resim görüntülemek için `<image>` öğesini kullanabilir ve aşağıdaki VML gösteriminde gösterildiği gibi **gain** özellik özniteliği için farklı bir değer ayarlayabilirsiniz:

              ![image1.jpg (5770 bayt)](images/image1.jpg) 

              
              ![image2-2.jpg (270 bayt)](images/image2-2.jpg) 

              
              ![image2-3.jpg (1919 bayt)](images/image2-3.jpg) 

              
              ![image2-4.jpg (3143 bayt)](images/image2-4.jpg) 

              
              ![image2-5.jpg (1724 bayt)](images/image2-5.jpg) 

              

```
<v:image style='width:100pt;height:80pt' src="image1.jpg" />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gain=0 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gain=0.5 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gain=3 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gain=-0.4 />
```
              **gain** özellik özniteliği 0 olarak ayarlandığında, karşıtlık olmadığından görüntünün tamamı gri olur. 
              **kazanç** özellik özniteliği 3 olarak ayarlandığında karşıtlık, 0,5 olarak ayarlandığındakinden daha belirgindir. 
              **kazanç** özellik özniteliği -0,4 gibi negatif bir değere ayarlandığında karşıtlık tersine döner.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## parlaklık

Farklı parlaklık ayarlarına sahip çeşitli resimleri görüntülemek için `<image>` öğesinin **blacklevel** özellik özniteliğini kullanabilirsiniz.

              **blacklevel** özellik özniteliğinin değeri 0 ile 1 arasında herhangi bir değer olabilir. Varsayılan olarak değer 0'dır ve özgün görüntüdeki parlaklık düzeyinin korunduğunu belirtir. 1 değeri en yüksek parlaklık düzeyini gösterir.

Örneğin, farklı parlaklık ayarlarına sahip beş resim görüntülemek için `<image>` öğesini kullanabilir ve aşağıdaki VML gösteriminde gösterildiği gibi **blacklevel** özellik özniteliği için farklı bir değer ayarlayabilirsiniz:

              ![image1.jpg (5770 bayt)](images/image1.jpg) 

              
              ![image3-2.jpg (2579 bayt)](images/image3-2.jpg) 

              
              ![image3-3.jpg (2330 bayt)](images/image3-3.jpg) 

              
              ![image3-4.jpg (2727 bayt)](images/image3-4.jpg) 

              
              ![image3-5.jpg (2435 bayt)](images/image3-5.jpg) 

              

```
<v:image style='width:100pt;height:80pt' src="image1.jpg" />
<v:image style='width:100pt;height:80pt' src="image1.jpg" blacklevel=0.1 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" blacklevel=0.2 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" blacklevel=-0.05 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" blacklevel=-0.15 />
```
              ![Başa Dön](images/top.gif) Başa Dön

               Başa Dön

## gri tonlamalı

Gri tonlamalı veya gri tonlamalı olmayan resimleri görüntülemek için `<image>` öğesinin **gri tonlamalı** özellik özniteliğini kullanabilirsiniz.

              **gri tonlamalı** özellik özniteliğinin değeri true veya false olabilir. Varsayılan olarak, görüntünün renkli görüntülenmesi için değer false olarak ayarlanır. Değer true olarak ayarlanırsa, görüntü gri tonlamalı olarak görüntülenir.

Örneğin, aşağıdaki resimde gösterildiği gibi, ilk görüntüde gri tonlamalı özniteliğinin (`<v:image style='width:100pt;height:80pt' src="image1.jpg" />` ) varsayılan ayarı (false) kullanılır. Bu nedenle, resim renkli olarak görüntülenir.

İkinci görüntü gri tonlama özniteliğini true (`<v:image style='width:100pt;height:80pt' src="image1.jpg" grayscale=true />` ) olarak ayarlar. Bu nedenle, resim aşağıdaki VML gösteriminde gösterildiği gibi gri tonlamalı olarak görüntülenir:

              ![image1.jpg (5770 bayt)](images/image1.jpg) 

              
              ![image4-2.jpg (2138 bayt)](images/image4-2.jpg) 

              

```
<v:image style='width:100pt;height:80pt' src="image1.jpg" />
<v:image style='width:100pt;height:80pt' src="image1.jpg"
grayscale=true />
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## gama

Farklı gama ayarlarına sahip resimleri görüntülemek için `<image>` öğesinin **gama** özellik özniteliğini kullanabilirsiniz.

Gama özelliği özniteliğinin değeri 0 ile 1 arasında herhangi bir değer olabilir. Varsayılan olarak, değer 1 olarak ayarlanır.

Örneğin, farklı gama ayarlarına sahip üç resim görüntülemek için `<image>` öğesini kullanabilir ve aşağıdaki VML gösteriminde gösterildiği gibi **gama** özellik özniteliğinin farklı bir değerini ayarlayabilirsiniz:

              ![image5-1.jpg (2714 bayt)](images/image5-1.jpg) 

              
              ![image5-2.jpg (2729 bayt)](images/image5-2.jpg) 

              
              ![image5-3.jpg (2726 bayt)](images/image5-3.jpg) 

              

```
<v:image style='width:100pt;height:80pt' src="image1.jpg" />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gamma=0 />
<v:image style='width:100pt;height:80pt' src="image1.jpg" gamma=0.5 />
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858408).

---

## web workshop ::  how to use vml on web pages ::  ::  path :: element
`web-workshop---how-to-use-vml-on-web-pages-----path--element.md`

					

					

Şekil çizmek için `<oval>`, `<line>`, `<polyline>`, `<curve>`, `<rect>`, `<roundrect>`ve `<arc>` gibi VML önceden tanımlanmış şekil öğelerini kullanabileceğinizi öğrendiniz. Bu konuda, şeklin ana hattını özelleştirmek için `<path>` alt öğesinin nasıl kullanılacağını göstereceğiz.

              `<path>` alt öğesini `<shape>` veya `<shapetype>` öğesinin içine yerleştirebilirsiniz. Daha sonra şeklin ana hattını özelleştirmek için `<path>` alt öğesinin özellik özniteliklerini kullanabilirsiniz.

Örneğin, aşağıdaki resimde gösterilen özelleştirilmiş şekli çizmek için, aşağıdaki VML gösteriminde gösterildiği gibi şeklin ana hattını tanımlamak için `<path>` alt öğesini kullanabilirsiniz:

              ![shape1.gif (1301 bayt)](images/shape1p.gif) 

              

```
<body>
<v:shape style='width:250;height:250' strokecolor="red" strokeweight="1.5pt"
fillcolor="blue" coordorigin="0 0" coordsize="200 200">
<v:path v="m 8,65 l 72,65, 92,11, 112,65, 174,65, 122,100, 142,155,
92,121, 42,155, 60,100 x e"/>
</v:shape>
</body>
```
- 
              `m 8,65`değerleri, çizimin (8,65) noktasından başladığını gösterir.
- 
              `l 72,65, 92,11, 112,65, 174,65, 122,100, 142,155, 92,121, 42,155, 60,100`değerler, düz bir çizginin geçerli noktada (8, 65) başladığını ve verilen noktada (72, 65) sona erdiğini gösterir ve bu da yeni geçerli nokta olur. Yeni bir çizgi geçerli noktada (72, 65) başlar ve verilen noktada sona erer ve bu da yeni geçerli nokta olur ve bu şekilde son noktaya (60, 100) kadar devam eder.
- 
              `x`, yolun geçerli noktadan (60, 100) başlayıp özgün noktada (8, 65) biten düz bir çizgiyle kapanacağını gösterir.
- 
              `e`çizimi durdur'u gösterir.

Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858391).

---

## web workshop ::  how to use vml on web pages ::  ::  shadow :: element
`web-workshop---how-to-use-vml-on-web-pages-----shadow--element.md`

					

					

Bu konuda, çeşitli gölge efektlerine sahip bir şekil çizmek için `<shadow>` alt öğesinin nasıl kullanılacağını göstereceğiz.

Gölgeli bir şekil çizmek için `<shadow>` alt öğesini `<shape>`, `<shapetype>`veya önceden tanımlanmış herhangi bir şekil öğesinin içine yerleştirebilirsiniz. Ardından gölgeyi özelleştirmek için `<shadow>` alt öğesinin özellik özniteliklerini kullanabilirsiniz.

Örneğin, aşağıdaki resimde gösterildiği gibi gölgeli bir şekil oluşturmak için Web sayfanızın `<BODY>` bölgesine aşağıdaki satırları yazabilirsiniz:

              ![shape1.gif (887 bayt)](images/shape1.gif) 

              

```
<v:oval style='width:120pt;height:80pt;' fillcolor="red">
<v:shadow on="t" type="perspective"
origin=".5,.5" offset="0,0"
matrix=",-92680f,,,,-95367431641e-17"/>
</v:oval>
```
- 
              `on="t"`ve`type="perspective"`, perspektif türünü kullanarak gölgeyi açmayı gösterir.
- 
              **kaynak**ve**uzaklığı**, gölgenin nereye çizileceğini belirtir.
- 
              `matrix="..."`perspektif dönüştürme matrisini belirtir.

Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858396).

---

## web workshop ::  how to use vml on web pages ::  ::  shapetype :: element
`web-workshop---how-to-use-vml-on-web-pages-----shapetype--element.md`

					

					

Bu konu başlığında, `<shapetype>` öğesini kullanarak sık kullanılan kendi şekillerinizi tanımlamayı ve ardından şekil türünden şekillerin örneğini oluşturmayı göstereceğiz.

Aynı veya benzer özelliklere sahip birçok şekil çizmek istiyorsanız, her şekil için aynı özellik özniteliklerini tekrar tekrar yazmanız gerekseydi yorucu olurdu. VML, bir şeklin prototipini tanımlayabilmeniz için `<shapetype>` öğesini sağlar. Daha sonra `<shape>` öğesini kullanarak aynı şekil türündeki şekillerin birçok kopyasının örneğini oluşturabilirsiniz.

Şekil türünü tanımlamak için üç adımı izleyebilir ve ardından şekil türünden bir şekil örneği oluşturabilirsiniz:

- bir `<shapetype>`öğesi yazın ve id özniteliğini belirterek bir ad verin.
- Özellik özniteliklerini veya alt öğelerini kullanarak şekil türünü açıklayın.
- bir `<shape>`öğesi yazarak şeklin örneğini oluşturma ve şeklin type özniteliğini shapetype id özniteliğine yönlendirme.

Örneğin, "MyShape" adlı bir şekil türü oluşturmak için aşağıdaki satırları yazın:

```
<v:shapetype id="MyShape" >
</v:shapetype>
```
Ardından, `fillcolor="red" strokecolor="blue"`gibi bazı özellik özniteliklerini ayarlayarak şekil türünü değiştirirsiniz. Alternatif olarak, şekil türünün içinde `<path>`, `<fill>`, `<stroke>` gibi alt öğeleri de kullanabilirsiniz (bu alt öğeler hakkında daha sonraki konularda konuşacağız).

```
<v:shapetype id="MyShape" fillcolor="red" strokecolor="blue"...>
</v:shapetype>
```
Ardından, aşağıdaki VML gösteriminde gösterildiği gibi `type="#MyShape"`belirterek "MyShape" şekil türündeki bir şeklin örneğini oluşturursunuz. Bu şekil, "MyShape" şekil türündeki tüm özellikleri devralır ve 100 ile 80 arasında bir boyuttaki kutu içinde görüntülenir.

```
<v:shape type="#MyShape" style='width:100;height:80'/>
```
Aşağıdaki VML gösteriminde gösterildiği gibi `type="#MyShape"` belirterek ve `fillcolor="maroon"`gibi bazı özelliklerini değiştirerek "Şeklim" şekil türünden başka bir şekil örneği oluşturabilirsiniz. Bu şekil, fillcolor özelliği dışındaki "MyShape" şekil türündeki tüm özellikleri devralır ve içeren kutusunda 70 ile 90 arasında bir boyutta görüntülenir.

```
<v:shape type="#MyShape" fillcolor="maroon"
style='width:70; height:90'/>
```
Yukarıdaki örnek için tam VML gösterimi aşağıda verilmiştir:

              ![type1-1.gif (477 bayt)](images/type1-1.gif) 

              
              ![type1-2.gif (471 bayt)](images/type1-2.gif) 

              

```
<body>
<v:shapetype id="MyShape" fillcolor="red" strokecolor="blue" coordsize="21600,21600"
path="m10860,2187c10451,1746,9529,1018,9015,730,7865,152,6685,,5415,,4175,
152,2995,575,1967,1305,1150,2187,575,3222,242,4220,,5410,242,6560,575,7597l10860,
21600,20995,7597c21480,6560,21600,5410,21480,4220,21115,3222,20420,2187,19632,
1305,18575,575,17425,152,16275,,15005,,13735,152,12705,730,12176,1018,11254,1746,
10860,2187xe">
</v:shapetype>
<v:shape type="#MyShape" style='width:100;height:80;'/>
<v:shape type="#MyShape" style='width:70;height:90;' fillcolor="maroon"/>
</body>
```
Öğrendiğiniz gibi, şekil bir şekil türünden örneklendiğinde, shapetype'tan tüm özellik özniteliklerini devralır. 
              `<shape>` öğesinin içindeki öznitelikleri yeniden tanımlayarak devralınan özniteliklerin bir kısmının veya tümünün üzerine yazabilirsiniz. Devralma işleminin yalnızca bir düzey olduğunu unutmayın. Bunun nedeni yalnızca bir `<shape>` öğesinin bir `<shapetype>` öğesine başvurabilmesidir. bir `<shapetype>` öğesi başka bir `<shapetype>` öğesine başvuramaz.

Ayrıca, şekil türü herhangi bir gruba ait değildir. Bu nedenle, `<shapetype>` öğesi kendi başına veya bir `<group>` öğesinin içinde görünebilir. Farklı grupların içinde aynı şekil türüne başvuran birçok şekil olabilir. Bir grubun içinde bir şekil türü görünürse, başka bir grupta yaşayan bir şekil yine de bu şekil türüne başvurabilir.

Örneğin, aşağıdaki VML gösteriminde, Rect1 ve Rect2 GroupA'da, Rect3 ise GroupB'dedir. Üç dikdörtgen de MyShape shapetype'tan oluşturulur.

```
<body>
...
<v:shapetype id="MyShape" fillcolor="blue" strokecolor="red"...>
</v:shapetype>
<v:group id="GroupA"...>
<v:shape id="Rect1" type="#MyShape" .../>
<v:shape id="Rect2" type="#MyShape" strokecolor="black".../>
</v:group>
<v:group id="GroupB"...>
<v:shape id="Rect3" type="#MyShape" fillcolor="green".../>
</v:group>
...
</body>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858387).

---

## web workshop ::  how to use vml on web pages ::  ::  stroke :: element
`web-workshop---how-to-use-vml-on-web-pages-----stroke--element.md`

					

					

              `<stroke>` kullanma

Öğrendiğiniz gibi, şeklin ana hattının rengini ve kalınlığını belirtmek için `<oval>`, `<line>`, `<polyline>`, `<curve>`, `<rect>`, `<roundrect>``<arc>` gibi önceden tanımlanmış bir şeklin **strokecolor** ve  özellik özniteliklerini kullanabilirsiniz. Bu konu başlığında, daha gelişmiş bir ana hattı olan bir şeklin nasıl çizileceğini göstereceğiz.

              `<stroke>` alt öğesini `<shape>`veya `<shapetype>`içine ya da şeklin ana hattını çizmeyi açıklamak için önceden tanımlanmış herhangi bir şekil öğesinin içine yerleştirebilirsiniz. Daha sonra anahattı özelleştirmek için `<stroke>` alt öğesinin özellik özniteliklerini (örneğin, [çizgi stili](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html#dashstyle), [opaklık](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html#opacity), [çizgi stili](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html#linestyle), [bağlantı stili](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html#joinstyle), [dolgu türü](web-workshop---how-to-use-vml-on-web-pages-----stroke--element.html#filltype)) kullanabilirsiniz.

              ![başa dön](images/top.gif) Başa dön

               Başa dön

## çizgi stili

Çeşitli tire stillerine sahip bir ana hat çizmek için `<stroke>` alt öğesinin **tire stili** özellik özniteliğini kullanabilirsiniz.

              **Örnekleri:**

              `<line>` öğesinin içinde `<v:stroke dashstyle="solid" />` belirtirseniz, aşağıdaki VML gösteriminde gösterildiği gibi düz bir çizgi oluşturabilirsiniz:

              ![solid.gif (96 bayt)](images/solid.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="solid" />
</v:line>
```
              **tire stili** özellik özniteliğini "nokta" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi noktalı bir çizgi oluşturabilirsiniz:

              ![dot.gif (144 bayt)](images/dot.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="dot" />
</v:line>
```
              **tire stili** özellik özniteliğini "tire" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi bir tire çizgisi oluşturabilirsiniz:

              ![dash.gif (137 bayt)](images/dash.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="dash" />
</v:line>
```
Eğer **tire stili** özelliğini "dashdot" olarak değiştirirseniz, aşağıdaki VML gösterimi gibi kesik ve nokta şeklinde bir stil oluşturabilirsiniz.

              ![dashdot.gif (145 bayt)](images/dashdot.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="dashdot" />
</v:line>
```
              **çizgi stili** özelliğini "longdash" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi uzun tireli stil ile bir çizgi oluşturabilirsiniz.

              ![longdash.gif (123 bayt)](images/longdash.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="longdash" />
</v:line>
```
              **çizgi stili** özellik özniteliğini "longdashdot" olarak değiştirirseniz, aşağıda VML formatında gösterildiği gibi uzun kesikli ve noktalı stile sahip bir çizgi oluşturabilirsiniz:

              ![longdashdot.gif (135 bayt)](images/longdashdot.gif) 

              

```
<v:line style='position:relative;' from="20pt,20pt" to="200pt,20pt"
strokecolor="red" strokeweight="2pt">
<v:stroke dashstyle="longdashdot" />
</v:line>
```
              `<rect>` öğesinin içine `<v:stroke dashstyle="dashdot" />` yerleştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi kesikli ve noktalı ana hattı olan bir dikdörtgen oluşturabilirsiniz:

              ![rect.gif (615 bayt)](images/rect.gif) 

              

```
<v:rect style='width:100pt;height:80pt' strokecolor="red" strokeweight="2pt"/>
<v:stroke dashstyle="dashdot" />
</v:rect>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## opaklık

              `<stroke>` alt öğesinin **opaklık** özellik özniteliğini kullanarak çeşitli opaklık stillerine sahip bir ana hat çizebilirsiniz. 
              **opaklık** özellik özniteliğinin değeri 0 ile 1 arasında bir sayı olabilir. Varsayılan olarak, tam opaklığı gösteren 1'dir.

              **Örnekleri:**

Aşağıdaki VML gösterimi tam opaklığa sahip bir çizgi oluşturur:

              ![line1.gif (96 bayt)](images/line1.gif) 

              

```
<v:line style='position:relative;' from="20pt,50pt" to="200pt,50pt" strokecolor="red"
strokeweight="2pt">
</v:line>
```
              `<line>` öğesinin içine `<v:stroke opacity="0.5" />` eklerseniz, aşağıdaki VML gösteriminde gösterildiği gibi 50% opaklığa sahip bir çizgi oluşturabilirsiniz:

              ![line2.gif (108 bayt)](images/line2.gif) 

              

```
<v:line style='position:relative;' from="20pt,50pt" to="200pt,50pt" strokecolor="red"
strokeweight="2pt">
<v:stroke opacity="0.5" />
</v:line>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## çizgi stili

Çeşitli çizgi stillerine sahip bir ana hat çizmek için `<stroke>` alt öğesinin **linestyle** özellik özniteliğini kullanabilirsiniz.

              **Örnekleri:**

              `<rect>` öğesinin içinde `<v:stroke linestyle="single" />` belirtirseniz, aşağıdaki VML gösteriminde gösterildiği gibi tek ana hatlı bir dikdörtgen oluşturabilirsiniz:

              ![single.gif (537 bayt)](images/single.gif) 

              

```
<v:rect style='width:120pt;height:80pt' strokecolor="red" strokeweight="10pt">
<v:stroke linestyle="single" />
</v:rect>
```
              **linestyle** özellik özniteliğini "thinthin" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi anahat (1:1:1) ile bir dikdörtgen oluşturabilirsiniz:

              ![thinthin.gif (642 bayt)](images/thinthin.gif) 

              

```
<v:rect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="10pt">
<v:stroke linestyle="thinthin" />
</v:rect>
```
              **linestyle** özellik özniteliğini "thinthick" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi ana hattı (1:1:2) olan bir dikdörtgen oluşturabilirsiniz:

              ![thinthick.gif (646 bayt)](images/thinthick.gif) 

              

```
<v:rect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="10pt">
<v:stroke linestyle="thinthick" />
</v:rect>
```
              **linestyle** özellik özniteliğini "thickthin" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi ana hattı (2:1:1) olan bir dikdörtgen oluşturabilirsiniz:

              ![thickthin.gif (676 bayt)](images/thickthin.gif) 

              

```
<v:rect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="10pt">
<v:stroke linestyle="thickthin" />
</v:rect>
```
              **linestyle** özellik özniteliğini "thickbetweenthin" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi ana hatlı bir dikdörtgen (1:1:2:1:1) oluşturabilirsiniz:

              ![thickbthin.gif (669 bayt)](images/thickbthin.gif) 

              

```
<v:rect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="10pt">
<v:stroke linestyle="thickbetweenthin" />
</v:rect>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## joinstyle

Satırların nasıl birleştiğini tanımlamak için `<stroke>` alt öğesinin **joinstyle** özniteliğini kullanabilirsiniz.

Örneğin, aşağıdaki çizimde gösterildiği gibi yuvarlak birleşim ana hattına sahip bir şekil oluşturmak için, aşağıdaki VML gösteriminde gösterildiği gibi `<polyline>` öğesinin içinde `<v:stroke joinstyle="round" />` belirtebilirsiniz:

              ![round.gif (660 bayt)](images/round.gif) 

              

```
<v:polyline
points="81pt,54pt,126pt,54pt,126pt,27pt,180pt,63pt,126pt,90pt,126pt,1in,81pt,1in"
strokecolor="red" strokeweight="20pt">
<v:stroke joinstyle="round" />
</v:polyline>
```
              **joinstyle** özellik özniteliğini "eğim" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi eğim-birleştirme ana hattına sahip bir şekil oluşturabilirsiniz:

              ![bevel.gif (650 bayt)](images/bevel.gif) 

              

```
<v:polyline
points="81pt,54pt,126pt,54pt,126pt,27pt,180pt,63pt,126pt,90pt,126pt,1in,81pt,1in"
strokecolor="red" strokeweight="20pt">
<v:stroke joinstyle="bevel" />
</v:polyline>
```
              **joinstyle** özellik özniteliğini "miter" olarak değiştirirseniz, aşağıdaki VML gösteriminde gösterildiği gibi, miter-join ana hattına sahip bir şekil oluşturabilirsiniz:

              ![miter.gif (702 bayt)](images/miter.gif) 

              

```
<v:polyline
points="81pt,54pt,126pt,54pt,126pt,27pt,180pt,63pt,126pt,90pt,126pt,1in,81pt,1in"
strokecolor="red" strokeweight="20pt">
<v:stroke joinstyle="miter" />
</v:polyline>
```
              ![başa dön](images/top.gif) Başa dön

               Başa dön

## doldurma türü

              `<stroke>` alt öğesinin **filltype** özellik özniteliğini kullanarak çeşitli dolgu efektleri içeren bir ana hat çizebilirsiniz.

              **Örnekleri:**

              `<roundrect>` öğesinin içinde `<v:stroke filltype="solid" />` belirtirseniz, aşağıdaki VML gösteriminde gösterildiği gibi düz doldurulmuş ana hatla yuvarlatılmış bir dikdörtgen oluşturabilirsiniz:

              ![solid.gif (701 bayt)](images/solidborder.gif) 

              

```
<v:roundrect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="15pt">
<v:stroke filltype="solid" />
</v:roundrect>
```
              **filltype** özellik özniteliğini "pattern" olarak değiştirirseniz, **src** özellik özniteliğini desen görüntüsü dosyasının konumuna işaret eder ve **color2** özellik özniteliğini ikinci desen rengine ayarlarsanız, aşağıdaki VML gösteriminde gösterildiği gibi desen ana hattıyla yuvarlatılmış dikdörtgen oluşturabilirsiniz:

              ![pattern.gif (1055 bayt)](images/pattern.gif) 

              

```
<v:roundrect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="15pt">
<v:stroke filltype="pattern" src="image.gif"
color2="green" />
</v:roundrect>
```
              **filltype** özellik özniteliğini "tile" olarak değiştirir ve **src** özellik özniteliğini görüntü dosyasının konumuna işaret ederseniz, aşağıdaki VML gösteriminde gösterildiği gibi kutucuklu ana hatlı yuvarlatılmış bir dikdörtgen oluşturabilirsiniz:

              ![tile.gif (6617 bayt)](images/tile.gif) 

              

```
<v:roundrect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="15pt">
<v:stroke filltype="tile" src="image2.gif" />
</v:roundrect>
```
              **filltype** özellik özniteliğini "frame" olarak değiştirir ve **src** özellik özniteliğini görüntü dosyasının konumuna işaret ederseniz, aşağıdaki VML gösteriminde gösterildiği gibi resim ana hattıyla yuvarlatılmış bir dikdörtgen oluşturabilirsiniz:

              ![frame.gif (6203 bayt)](images/frame.gif) 

              

```
<v:roundrect style='width:120pt;height:80pt' strokecolor="red"
strokeweight="15pt">
<v:stroke filltype="frame" src="image2.gif" />
</v:roundrect>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858395).

---

## web workshop ::  how to use vml on web pages ::  ::  textbox :: element
`web-workshop---how-to-use-vml-on-web-pages-----textbox--element.md`

					

					

## Örnekler:

Dikdörtgene metin eklemek için, Web sayfanızın `<BODY>` bölgesine aşağıdaki satırları yazabilirsiniz:

```
<body>
<v:rect style='width:120pt;height:80pt;' fillcolor="red">
<v:textbox>
I'm attaching some text to this shape!!!
</v:textbox>
</v:rect>
</body>
```
Gradyan dolgulu yuvarlatılmış dikdörtgene köprü eklemek için, Web sayfanızın `<BODY>` bölgesine aşağıdaki satırları yazabilirsiniz:

              ![textbox2.gif (1147 bayt)](images/textbox2.gif) 

              

```
<body>
<v:roundrect style='width:80pt;height:30pt;' fillcolor="red">
<v:fill type="gradient" />
<v:textbox>
<a href="https://home.microsoft.com/"> Click here</a>
</v:textbox>
</v:roundrect>
</body>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858397).

---

## web workshop ::  how to use vml on web pages ::  ::  textpath :: element
`web-workshop---how-to-use-vml-on-web-pages-----textpath--element.md`

					

					

Not/Ek (Depending on the specific context, either "Not" or "Ek" might be more appropriate.)

Bu konu başlığında, çeşitli stiller içeren metin çizmek için `<textpath>` öğesinin nasıl kullanılacağını göstereceğiz.

metin çizmek için `<textpath>` alt öğesini `<shape>` veya `<shapetype>` içine yerleştirebilirsiniz. Ardından, metni özelleştirmek için `<textpath>` alt öğesinin özellik özniteliklerini kullanabilirsiniz. Metnin ana hattını tanımlamak için `<formulas>` alt öğesini de kullanabilirsiniz.

Örneğin, aşağıdaki resimde gösterilen metni oluşturmak için aşağıdaki VML gösterimini yazabilirsiniz. metnin ana hattı için bir prototip tanımlamak üzere `<shapetype>` öğesini kullandığımıza dikkat edin. Ardından aynı şekil türündeki iki şeklin örneğini oluştururuz. Farklı metin görüntülemek için **dize** özellik özniteliğini değiştirebilirsiniz.

              ![shape1-1.gif (4898 bayt)](images/shape1-1t.gif) 

              

              ![shape1-2.gif (2789 bayt)](images/shape1-2t.gif) 

              

```
<v:shapetype id="MyShape"
coordsize="21600,21600" adj="9931"
path="m0@0c7200@2,14400@1,21600,0m0@5c7200@6,14400@6,21600@5e">
<v:formulas>
<v:f eqn="val #0"/>
<v:f eqn="prod #0 3 4"/>
<v:f eqn="prod #0 5 4"/>
<v:f eqn="prod #0 3 8"/>
<v:f eqn="prod #0 1 8"/>
<v:f eqn="sum 21600 0 @3"/>
<v:f eqn="sum @4 21600 0"/>
<v:f eqn="prod #0 1 2"/>
<v:f eqn="prod @5 1 2"/>
<v:f eqn="sum @7 @8 0"/>
<v:f eqn="prod #0 7 8"/>
<v:f eqn="prod @5 1 3"/>
<v:f eqn="sum @1 @2 0"/>
<v:f eqn="sum @12 @0 0"/>
<v:f eqn="prod @13 1 4"/>
<v:f eqn="sum @11 14400 @14"/>
</v:formulas>
<v:path textpathok="t" />
<v:textpath on="t" fitshape="t" xscale="t"/>
</v:shapetype>
<v:shape type="#MyShape" style='position:relative; top:5; left:5;
width:261.6pt;height:71.45pt;' adj="8717" fillcolor="red" strokeweight="1pt">
<v:fill method="linear sigma" focus="100%" type="gradient"/>
<v:shadow on="t" offset="3pt"/> <v:textpath
style='font-family:"Arial Black";v-text-kern:t' trim="t"
fitpath="t" xscale="f" string="Hello World !"/>
</v:shape>
<v:shape type="#MyShape" style='position:relative; top:120; left:5; width:207pt;
height:63pt;' adj="8717" fillcolor="blue" strokeweight="2pt">
<v:fill method="linear sigma" focus="100%" type="gradient"/>
<v:shadow on="t" offset="3pt"/>
<v:textpath style='font-family:"Times New Roman";v-text-kern:t'
trim="t" fitpath="t" xscale="f" string="VML"/>
</v:shape>
```
Bu öğe hakkında daha fazla bilgi için bkz. [VML belirtimi](https://www.w3.org/TR/NOTE-VML#-toc416858398).

---

## msdn online vml arc element
`msdn-online-vml-arc-element.md`

					

					

Önceden tanımlanmış yay şekli.

              **Arc**, [startangle](msdn-online-vml-startangle-attribute.html) ve [ özniteliklerini kullanır.](msdn-online-vml-endangle-attribute.html)

Aşağıda, görüntü oluşturmak için gereken en düşük kod yer alır.

```
   <v:arc
   style="top:10;left:10;width:200;height:200"
   startangle="90" endangle="270">
   </v:arc>
```

---

## msdn online vml callout element
`msdn-online-vml-callout-element.md`

					

					

Bir şekil için açıklama balonu tanımlar.

Aşağıdaki öznitelikler açıklama balonunu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [AccentBar](msdn-online-vml-accentbar-attribute.html) | Açıklama balonuyla bir vurgu çubuğunun kullanılıp kullanılmayacağını belirler. | 
| [Açı](angle-attribute--callout--vml.html) | Açıklama balonunun şeklin sınırlayıcı kutusuna göre yaptığı açıyı tanımlar. | 
| [Mesafe](msdn-online-vml-distance-attribute.html) | Açıklama balonunun bırakma mesafesini tanımlar. | 
| [Bırakma](msdn-online-vml-drop-attribute.html) | Açıklama balonunun nereye yerleştirileceğini belirler. | 
| DropAuto | Belirtme çizgisinin otomatik olarak bırakılıp bırakılmayacağını belirler. | 
| [Ext](ext-attribute--callout--vml.html) | Belirtme çizgisinin nasıl işlendiğini tanımlar. | 
| [Boşluk](msdn-online-vml-gap-attribute.html) | Açıklama balonunun sınırlayıcı dikdörtgeninden uzaklığını tanımlar. | 
| [Uzunluğu](msdn-online-vml-length-attribute.html) | Açıklama balonunun uzunluğunu tanımlar. | 
| [LengthSpecified](msdn-online-vml-lengthspecified-attribute.html) | Açıklama balonu için Lengthözniteliğinin kullanılıp kullanılmayacağını belirler. | 
| [MinusX](msdn-online-vml-minusx-attribute.html) | Açıklama balonunun x ekseni boyunca çevrilip çevrilmeyeceğini belirler. | 
| [EksiY](msdn-online-vml-minusy-attribute.html) | Belirtme çizgisinin y ekseni boyunca çevrilip çevrilmeyeceğini belirler. | 
| ['da](on-attribute--callout--vml.html) | Şeklin belirtme çizgisi olup olmadığını belirler. | 
| TextBorder | Belirtme çizgisinin metin kenarlı olup olmayacağını belirler. | 
| [Tür](type-attribute--callout--vml.html) | Açıklama balonu türünü tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

              **Belirtme Çizgisi** öğesi, VML için Microsoft Office Uzantısıdır.

---

## msdn online vml curve element
`msdn-online-vml-curve-element.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Predefined curve shape.

**Curve** uses the [to](to-attribute--curve--vml.html), [from](from-attribute--curve--vml.html), [control1](msdn-online-vml-control1-attribute.html), and [control2](msdn-online-vml-control2-attribute.html) attributes.

The following is the minimum code needed to produce an image.

```
   <v:curve
   from="10pt,10pt" to="100pt,10pt"
   control1="40pt,30pt" control2="70pt,30pt">
   </v:curve>
```

---

## msdn online vml extrusion element
`msdn-online-vml-extrusion-element.md`

					

					

Şekil için ekstrüzyon tanımlar.

Aşağıdaki öznitelikler bir ekstrüzyonu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| AutoRotationCenter | Döndürme merkezinin ekstrüzyonun geometrik merkezi olup olmayacağını belirler. | 
| BackDepth | Geriye doğru ekstrüzyon miktarını tanımlar. | 
| parlaklık | Bir sahnenin parlaklık miktarını belirtir. | 
| [Renk](color-attribute--extrusion--vml.html) | Ekstrüzyon yüzlerinin rengini tanımlar. | 
| [ColorMode](msdn-online-vml-colormode-attribute.html) | Ekstrüzyon rengi modunu belirler. | 
| [Fark](msdn-online-vml-diffusity-attribute.html) | Yansıtılan ışığın ekstrüze edilmiş bir şekilden yayılma miktarını tanımlar. | 
| [Edge](msdn-online-vml-edge-attribute.html) | Ekstrüzyon kenarlarının belirgin eğimini tanımlar. | 
| [Ext](ext-attribute--extrusion--vml.html) | Grafik düzenleyiciler için varsayılan ekstrüzyon davranışını tanımlar. | 
| [Model](msdn-online-vml-facet-attribute.html) | Bir ekstrüzyonun eğri yüzeylerini tanımlamak için kullanılan model sayısını tanımlar. | 
| foreDepth | İleriye doğru ekstrüzyon miktarını tanımlar. | 
| [LightFace](msdn-online-vml-lightface-attribute.html) | Ekstrüzyonun ön yüzünün aydınlatmadaki değişikliklere yanıt verip vermeyeceğini belirler. | 
| [LightHarsh](msdn-online-vml-lightharsh-attribute.html) | Birincil ışık kaynağının sert olup olmayacağını belirler. | 
| [LightHarsh2](msdn-online-vml-lightharsh2-attribute.html) | İkincil ışık kaynağının sert olup olmayacağını belirler. | 
| [LightLevel](msdn-online-vml-lightlevel-attribute.html) | Sahne için birincil ışık kaynağının yoğunluğunu tanımlar. | 
| [LightLevel2](msdn-online-vml-lightlevel2-attribute.html) | Sahne için ikincil ışık kaynağının yoğunluğunu tanımlar. | 
| [LightPosition](msdn-online-vml-lightposition-attribute.html) | Bir sahnedeki birincil ışığın konumunu belirtir. | 
| [LightPosition2](msdn-online-vml-lightposition2-attribute.html) | Bir sahnedeki ikincil ışığın konumunu belirtir. | 
| LockRotationCenter | Ekstrüde edilen nesnenin döndürmesinin RotationAngleözniteliği tarafından belirtilip belirtilmedidiğini belirler. | 
| [Metal](msdn-online-vml-metal-attribute.html) | Ekstrüde edilmiş şeklin yüzeyinin metale benzeyip benzemeyeceğini belirler. | 
| ['da](on-attribute--extrusion--vml.html) | Ekstrüzyon görüntülenip görüntülenmeyeceğini belirler. | 
| [Yönlendirme](msdn-online-vml-orientation-attribute.html) | Şeklin etrafında döndürüleceği vektörün belirtir. | 
| [OrientationAngle](msdn-online-vml-orientationangle-attribute.html) | Bir ekstrüzyonun yönlendirme etrafında döndürdüğünü açıyı tanımlar. | 
| [Düzlemi](msdn-online-vml-plane-attribute.html) | Ekstrüzyona doğru açılarda olan düzlemi belirtir. | 
| [İşleme](msdn-online-vml-render-attribute.html) | Ekstrüzyonun işleme modunu tanımlar. | 
| [RotationAngle](msdn-online-vml-rotationangle-attribute.html) | Nesnenin x ve y eksenleri hakkındaki döndürmesini belirtir. | 
| [RotationCenter](msdn-online-vml-rotationcenter-attribute.html) | Şeklin döndürme merkezini belirtir. | 
| [Shininess](msdn-online-vml-shininess-attribute.html) | Ekstrüzyon yüzeyinin yansıtılmış ışığının konsantrasyonunu tanımlar. | 
| [SkewAmt](msdn-online-vml-skewamt-attribute.html) | Bir ekstrüzyonun çarpıklık miktarını tanımlar. | 
| [SkewAngle](msdn-online-vml-skewangle-attribute.html) | Bir ekstrüzyonun eğriltme açısını tanımlar. | 
| [Belirtim](msdn-online-vml-specularity-attribute.html) | Ekstrüde edilmiş şeklin belirtimini tanımlar. | 
| [Tür](type-attribute--extrusion--vml.html) | Şeklin ekstrüzyon şeklini tanımlar. | 
| [Viewpoint](msdn-online-vml-viewpoint-attribute.html) | Gözlemcinin bakış açısını tanımlar. | 
| [ViewpointOrigin](msdn-online-vml-viewpointorigin-attribute.html) | Şeklin sınırlayıcı kutusu içindeki görünüm noktasının kaynağını tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Ayrıca, ['da özniteliği ](on-attribute--extrusion--vml.html)**True**olarak ayarlanmalıdır.

Aşağıda, ekstrüzyon oluşturmak için gereken en düşük kod yer almaktadır.

```
   <v:rect style="width:50px;height:50px">
   <v:extrusion on="True"/>
   </v:rect>
```
              **Örnekleri**

---

## msdn online vml f element
`msdn-online-vml-f-element.md`

					

					

Şekil için bir formül tanımlar.

Aşağıdaki öznitelik bir formülü değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Eqn](msdn-online-vml-eqn-attribute.html) | Formül tarafından kullanılan denklemi tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

---

## msdn online vml fill element
`msdn-online-vml-fill-element.md`

					

					

Şekil için dolgu tanımlar.

Aşağıdaki öznitelikler bir dolguyu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [AlignShape](msdn-online-vml-alignshape-attribute.html) | Resmin bir şekille hizalanıp hizalamayacağını belirler. | 
| AltHRef | Görüntü için alternatif bir başvuru belirtir. | 
| [Açı](angle-attribute--fill--vml.html) | Gradyan dolgunun açısını tanımlar. | 
| [
              ](msdn-online-vml-aspect-attribute.html) | Dolgu görüntüsü yönünün nasıl korunacağını belirtir. | 
| [Renk](color-attribute--fill--vml.html) | Dolgunun rengini tanımlar. | 
| [Color2](color2-attribute--fill--vml.html) | Dolgu için ikinci rengi tanımlar. | 
| [Renkler](msdn-online-vml-colors-attribute.html) | Gradyan dolgu için birden çok renk tanımlar. | 
| DetectMouseClick | Fare tıklaması algılanıp algılanamadıyacağını belirler. | 
| [Odak](msdn-online-vml-focus-attribute.html) | Doğrusal gradyan dolgunun merkezini tanımlar. | 
| [FocusPosition](msdn-online-vml-focusposition-attribute.html) | Radyal gradyan dolgunun merkezini tanımlar. | 
| [Odaklama](msdn-online-vml-focussize-attribute.html) | Radyal dolgu için odak boyutunu tanımlar. | 
| [HRef](https://learn.microsoft.com/tr-tr/previous-versions/windows/internet-explorer/ie-developer/platform-apis/bb229574(v=vs.85)) | Özgün görüntü dosyasının URL'sini tanımlar. | 
| [Kimliği](id-attribute--fill--vml.html) | Dolgu için benzersiz bir tanımlayıcı tanımlar. | 
| [Yöntemi](msdn-online-vml-method-attribute.html) | Gradyan dolgu oluşturmak için kullanılan yöntemi tanımlar. | 
| ['da](on-attribute--fill--vml.html) | Dolgunun görüntülenip görüntülenmeyeceğini belirler. | 
| [Opaklık](opacity-attribute--fill--vml.html) | Dolgunun saydamlığını tanımlar. | 
| [Opacity2](msdn-online-vml-opacity2-attribute.html) | İkinci dolgu renginin saydamlığını tanımlar. | 
| [Kaynak](origin-attribute--fill--vml.html) | Görüntünün merkezini tanımlar. | 
| [Konum](position-attribute--fill--vml.html) | Görüntünün konumunu tanımlar. | 
| [Boyutu](size-attribute--fill--vml.html) | Görüntünün boyutunu tanımlar. | 
| [Src](src-attribute--fill--vml.html) | Dolgu için yüklenecek görüntüyü tanımlar. | 
| [Başlık](title-attribute--fill--vml.html) | Dolgu başlığını tanımlar. | 
| [Tür](type-attribute--fill--vml.html) | Dolgu türünü tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Aşağıdaki kodda bir şekil için basit bir gradyan dolgu gösterilmektedir.

```
   <v:shape
   style="position:relative;top:1;left:1;width:400;height:400"
   path = "m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type=gradient color="blue" color2="yellow"/>
   </v:shape>
```
              **Örnekleri**

---

## msdn online vml formulas element
`msdn-online-vml-formulas-element.md`

					

					

Bir şekil için formül koleksiyonunu tanımlar.

Bu öğenin özelliği yok. Aşağıdaki alt öğe **Formüller**için geçerlidir.

| Öğe | Açıklama | 
|---|---|
| [F](msdn-online-vml-f-element.html) | Şeklin tek bir formülünü belirler. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

---

## msdn online vml group element
`msdn-online-vml-group-element.md`

					

					

Şekilleri toplamak için kullanılabilecek bir grup tanımlar.

Bu öğe, aşağıdakiler dışında şekille aynı öznitelikleri destekler:

- Gizli
- 
              **türü**
- 
              **adj**
- 
              **yol**
- 
              **spid**
- 
              **opaklık**
- 
              **chromakey**
- 
              **vuruşlu**
- 
              **strokecolor**
- 
              **vuruş ağırlığı**
- 
              **doldurulmuş**
- 
              **dolgu rengi**
- 
              **spt**
- 
              **kural başlatıcı**
- 
              **ruleproxy**
- bağlayıcı türü
- 
              **bwmode**
- 
              **bwpure**
- 
              **normal**
- 
              **forcedash**
- oleicon
- 
              **tercihli**
- ole

              **Group**ile yalnızca aşağıdaki alt öğeler kullanılabilir.

- 
              **Grup**
- 
              **Shapetype**
- Şekil
- 
              **Kilitleme**

              **Örnek**

Aşağıdaki örnekte bir grubun nasıl tanımlanacağı gösterilmektedir.

```
<!-- Include the VML behavior -->
<style>v\: * { behavior: url(#default#VML);display:inline-block }</style>
<!-- Declare the VML namespace -->
<xml:namespace ns="urn:schemas-microsoft-com:vml" prefix="v"/>
<v:group id="group1" style="left:10px;top:10px;width:50px;height:50px;"
  coordorigin="0,0" coordsize="6000,6000">
<v:shape id="_x0000_s2051"
  style='position:relative;left:234.75pt;top:208.875pt;width:235.25pt;height:128.875pt'
  coordsize="3765,2060"
  path="m1285,251l1126,469,580,1009,,1285,25,1412,93,1547,194,1673,1017,2026,2312,2060,3209,1756,3765,1388,3278,680,3059,319,2976,,1285,251,1285,251xe"
  fillcolor="#bcbcd6" stroked="f">
  <v:path arrowok="t"/>
 </v:shape>
 <v:shape id="_x0000_s2052" style='position:relative;left:314.625pt;
  top:140.5pt;width:104pt;height:102pt' coordsize="1663,1633"
  path="m0,1355l177,1498,353,1582,840,1633,1378,1498,1663,1295,1545,456,1260,10,1025,,656,260,253,874,,1355,,1355xe"
  fillcolor="#99ebff" stroked="f">
  <v:path arrowok="t"/>
 </v:shape>
</v:group>
```

---

## msdn online vml h element
`msdn-online-vml-h-element.md`

					

					

Şeklin tutamacını tanımlar.

Aşağıdaki öznitelikler bir tanıtıcıyı değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| InvX | Tanıtıcının xkonumunun ters çevrilip çevrilmediğini belirler. | 
| [InvY](msdn-online-vml-invy-attribute.html) | tanıtıcının ykonumunun ters çevrilip çevrilmediğini belirler. | 
| [Eşleme](msdn-online-vml-map-attribute.html) | Bir tanıtıcının eşleme aralığını tanımlar. | 
| Kutupsal | Kutup tutamaçlarının orta konumunu tanımlar. | 
| [Konum](position-attribute--h--vml.html) | tanıtıcının xveydeğerlerini belirtir. | 
| RadiusRange | Kutup tutamacının aralığını tanımlar. | 
| [Anahtarı](msdn-online-vml-switch-attribute.html) | Tanıtıcı yönlerinin değiştirilip değiştirilmediğini belirler. | 
| [XRange](msdn-online-vml-xrange-attribute.html) | Bir tanıtıcının xaralığını tanımlar. | 
| [YRange](msdn-online-vml-yrange-attribute.html) | Bir tanıtıcının yaralığını tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

---

## msdn online vml handles element
`msdn-online-vml-handles-element.md`

					

					

Bir şekil için tanıtıcı koleksiyonunu tanımlar.

Bu öğenin özelliği yok. Aşağıdaki alt öğe **Tanıtıcı**için geçerlidir.

| Öğe | Açıklama | 
|---|---|
| [H](msdn-online-vml-h-element.html) | Şeklin tek tutamacını belirler. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

---

## msdn online vml image element
`msdn-online-vml-image-element.md`

					

					

Önceden tanımlanmış görüntü şekli.

              **Açıklamalar**

Aşağıda, görüntü oluşturmak için gereken en düşük kod yer alır.

```
   <v:image
   src="../art/zip.gif"
   style="position:relative;top:1;left:1;width:50;height:50">
   </v:image>
```

---

## msdn online vml imagedata element
`msdn-online-vml-imagedata-element.md`

					

					

Şekil için bir görüntü tanımlar.

Aşağıdaki öznitelikler bir görüntüyü değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| AltHRef | Görüntü için alternatif bir başvuru belirtir. | 
| [Bilevel](msdn-online-vml-bilevel-attribute.html) | Görüntünün siyah beyaz görüntülenip görüntülenmeyeceğini belirler. | 
| [BlackLevel](msdn-online-vml-blacklevel-attribute.html) | Bir görüntüdeki siyahın yoğunluğunu belirler. | 
| [Chromakey](msdn-online-vml-chromakey-attribute.html) | Paletteki saydam olarak işlenecek rengi tanımlar. | 
| [CropBottom](msdn-online-vml-cropbottom-attribute.html) | Alt taraftan resim kaldırma yüzdesini tanımlar. | 
| CropLeft | Sol taraftan resim kaldırma yüzdesini tanımlar. | 
| [Kırpma Hakkı](msdn-online-vml-cropright-attribute.html) | Sağ taraftan resim kaldırma yüzdesini tanımlar. | 
| [KırpmaTopu](msdn-online-vml-croptop-attribute.html) | Üst taraftan resim kaldırma yüzdesini tanımlar. | 
| DetectMouseClick | Fare tıklaması algılanıp algılanmayacağını belirler. | 
| [EmbossColor](msdn-online-vml-embosscolor-attribute.html) | Kabarmış renk efektlerinin rengini tanımlar. | 
| [Kazanç](msdn-online-vml-gain-attribute.html) | Bir görüntüdeki tüm renklerin yoğunluğunu tanımlar. | 
| gama | Görüntünün karşıtlık miktarını tanımlar. | 
| Gri Tonlamalı | Resmin gri tonlamalı modda görüntülenip görüntülenmeyeceğini belirler. | 
| [HRef](https://learn.microsoft.com/tr-tr/previous-versions/windows/internet-explorer/ie-developer/platform-apis/bb229574(v=vs.85)) | Görüntünün URL'sini tanımlar. | 
| [Kimliği](id-attribute--image--vml.html) | Görüntü için benzersiz bir tanımlayıcı tanımlar. | 
| film | Bir film görüntüsünün işaretçisini tanımlar. | 
| OLEID | Görüntünün OLE kimliğini depolar. | 
| [Src](src-attribute--imagedata--vml.html) | Görüntü için bir kaynak tanımlar. | 
| [Başlık](title-attribute--imagedata--vml.html) | Görüntünün başlığını tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Buna ek olarak, [ Src](src-attribute--imagedata--vml.html) özniteliği bir görüntüye işaret etmelidir.

Aşağıda, görüntü oluşturmak için gereken en düşük kod yer alır.

```
   <v:rect
   style="position:relative;top:1;left:1;width:50;height:50">
   <v:imagedata src="../art/kids.jpg"/>
   </v:rect>
```

VML'nin yayın öncesi sürümlerinde, bu öğe **Image** olarak adlandırıldı.

              **Örnekleri**

- 
              [Basit ImageData Örneği](https://samples.msdn.microsoft.com/workshop/samples/vml/shape/image/t_image.md)
- dinamik görüntüveri örneği

---

## msdn online vml line element
`msdn-online-vml-line-element.md`

					

					

Önceden tanımlanmış çizgi şekli.

Line, [ve ](from-attribute--line--vml.html)[ özniteliklerine kullanır.](to-attribute--line--vml.html)

              **Açıklamalar**

Aşağıda, bir satır oluşturmak için gereken en düşük kod yer alır.

```
   <v:line
   from="10,10" to="100,100">
   </v:line>
```

---

## msdn online vml locks element
`msdn-online-vml-locks-element.md`

					

					

Şekil için bir kilit tanımlar.

Aşağıdaki öznitelikler bir kilidi değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [AdjustHandles](msdn-online-vml-adjusthandles-attribute.html) | Şeklin tutamaçlarının düzenlenip düzenlenemeyeceğini belirler. | 
| [AspectRatio](msdn-online-vml-aspectratio-attribute.html) | Bir şeklin en boy oranının düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. | 
| Kırpma | Düzenleyicide kırpmaya izin verilip verilmeyeceğini belirler. | 
| [Ext](ext-attribute--lock--vml.html) | Grafik düzenleyici için kilitleme eylemlerinin davranışını tanımlar. | 
| [Gruplandırma](msdn-online-vml-grouping-attribute.html) | Şekillerin düzenleyicide gruplandırılıp gruplandırılamayacağını belirler. | 
| [Konum](position-attribute--lock--vml.html) | Bir şeklin konumunun düzenleyicide kilitlenip kilitlenmediğini belirler. | 
| [Döndürme](rotation-attribute--lock--vml.html) | Düzenleyicide şekillerin döndürülebilmesine izin verilip verilmeyeceğini belirler. | 
| seçim | Şeklin düzenleyicide seçilebilir olup olmadığını belirler. | 
| [ShapeType](msdn-online-vml-shapetype-attribute.html) | Otomatik Şekiller türünün düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. | 
| metin | Şekle eklenen metnin düzenlenip düzenlenemeyeceğini belirler. | 
| [Köşeleri](msdn-online-vml-vertices-attribute.html) | Bir yolun köşelerinin düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

              **Locks** öğesi, VML için Bir Microsoft Office Uzantısıdır.

---

## msdn online vml oval element
`msdn-online-vml-oval-element.md`

					

					

Önceden tanımlanmış oval şekil.

              **Açıklamalar**

Aşağıda oval oluşturmak için gereken en düşük kod yer almaktadır.

```
   <v:oval
   fillcolor="green"
   style="top:1;left:1;width:50;height:50">
   </v:oval>
```

---

## msdn online vml path element
`msdn-online-vml-path-element.md`

					

					

Şeklin yolunu tanımlar.

Aşağıdaki öznitelikler gölgeyi değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Arrowok](msdn-online-vml-arrowok-attribute.html) | Ok uçlarının görüntülenip görüntülenmeyeceğini belirler. | 
| ConnectAngles | Eğrinin bir bağlantı noktasına nasıl bağlanacağını belirtir. | 
| ConnectLocs | Bir yol üzerindeki bağlantı noktalarının konumunu tanımlar. | 
| ConnectType | Şekilleri diğer şekillere eklemek için kullanılan bağlantı noktası türünü tanımlar. | 
| [ExtrusionOK](msdn-online-vml-extrusionok-attribute.html) | Ekstrüzyon görüntülenip görüntülenmeyeceğini belirler. | 
| [FillOK](msdn-online-vml-fillok-attribute.html) | Dolgu görüntülenip görüntülenmeyeceğini belirler. | 
| GradyanShapeOK | Gradyan şeklin görüntülenip görüntülenmeyeceğini belirler. | 
| [Kimliği](id-attribute--path--vml.html) | Yol için benzersiz bir tanımlayıcı tanımlar. | 
| [Limuzin](msdn-online-vml-limo-attribute.html) | Yol üzerinde bir esnetme noktası tanımlar. | 
| [ShadowOK](msdn-online-vml-shadowok-attribute.html) | Bir gölgenin görüntülenip görüntülenmeyeceğini belirler. | 
| [StrokeOK](msdn-online-vml-strokeok-attribute.html) | Bir vuruşun görüntülenip görüntülenmeyeceğini belirler. | 
| TextBoxRect | Bir şeklin içinde bir veya daha fazla metin kutusu tanımlar. | 
| TextPathOK | Metin yolu görüntülenip görüntülenmeyeceğini belirler. | 
| [V](msdn-online-vml-v-attribute.html) | Yolu oluşturan komutları tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Aşağıdaki kodda yol içeren bir şeklin nasıl tanımlanacağı gösterilmektedir.

```
   <v:shape strokecolor="red"
   coordorigin="0 0" coordsize="200 200"
   style="top:1;left:1;width:50;height:50">
   <v:path v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```
              **Path**[V](msdn-online-vml-v-attribute.html) özniteliğinin [Shape](shape-element--vml.html)[Path](msdn-online-vml-path-attribute.html) özniteliğinin yerini alır.

              **Örnekleri**

---

## msdn online vml polyline element
`msdn-online-vml-polyline-element.md`

					

					

Önceden tanımlanmış çok çizgili şekil.

              **Polyline**[noktaları](msdn-online-vml-points-attribute.html) özniteliğini kullanır.

              **Açıklamalar**

Aşağıda, bir çok çizgi oluşturmak için gereken en düşük kod yer alır.

```
   <v:polyline
   points="10pt,10pt 100pt,100pt">
   </v:polyline>
```

---

## msdn online vml rect element
`msdn-online-vml-rect-element.md`

					

					

Önceden tanımlanmış dikdörtgen şekli.

Açıklamalar

Aşağıda, bir düzeltme oluşturmak için gereken en düşük kod yer alır.

```
   <v:rect
   fillcolor="green"
   style="top:1;left:1;width:50;height:50">
   </v:rect>
```

---

## msdn online vml roundrect element
`msdn-online-vml-roundrect-element.md`

					

					

Önceden tanımlanmış yuvarlak dikdörtgen şekli.

              **RoundRect**[ArcSize](msdn-online-vml-arcsize-attribute.html) özniteliğini kullanır.

              **Açıklamalar**

Yuvarlak bir düzeltme oluşturmak için gereken minimum kod aşağıdadır.

```
   <v:roundrect
   fillcolor="green"
   style="top:1;left:1;width:50;height:50">
   </v:roundrect>
```

---

## msdn online vml shadow element
`msdn-online-vml-shadow-element.md`

					

					

Bir şekil için gölge tanımlar.

Aşağıdaki öznitelikler gölgeyi değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Renk](color-attribute--shadow--vml.html) | Gölgenin rengini tanımlar. | 
| [Color2](color2-attribute--shadow--vml.html) | Gölgenin ikinci rengini tanımlar. | 
| [Kimliği](id-attribute--shadow--vml.html) | Gölgenin benzersiz tanımlayıcısını belirtir. | 
| [Matris](matrix-attribute--shadow--vml.html) | Gölgenin perspektif dönüşümünü tanımlar. | 
| [Belirsiz](msdn-online-vml-obscured-attribute.html) | Gölgenin saydam olup olmadığını belirler. | 
| [Uzaklık](offset-attribute--shadow--vml.html) | Gölgenin şeklin ötesine ne kadar uzanır tanımlar. | 
| [Offset2](msdn-online-vml-offset2-attribute.html) | İkinci bir uzaklığı tanımlar. | 
| ['da](on-attribute--shadow--vml.html) | Bir gölgenin görüntülenip görüntülenmeyeceğini belirler. | 
| [Opaklık](opacity-attribute--shadow--vml.html) | Gölgenin saydamlığını belirler. | 
| [Kaynak](origin-attribute--shadow--vml.html) | Gölgenin merkezini tanımlar. | 
| [Tür](type-attribute--shadow--vml.html) | Gölge türünü belirtir. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Ayrıca, ['da özniteliği ](on-attribute--shadow--vml.html)**True**olarak ayarlanmalıdır.

Gölge oluşturmak için gereken en düşük kod aşağıdadır.

```
   <v:rect
   fillcolor="green"
   style="top:1;left:1;width:50;height:50">
   <v:shadow on="True"/>
   </v:rect>
```
Varsayılan uzaklık 2pt,2pt olduğundan, [Uzaklık](offset-attribute--shadow--vml.html) değerlerini artırmadığınız sürece gölgeyi fark edemeyebilirsiniz.

              **Örnekleri**

- 
              [Basit Gölge Örneği](https://samples.msdn.microsoft.com/workshop/samples/vml/shape/shadow/t_shadow.md)
- dinamik gölge örneği

---

## msdn online vml shapetype element
`msdn-online-vml-shapetype-element.md`

					

					

Başka şekiller oluşturmak için kullanılabilecek bir şekil tanımlar.

Aşağıdaki öznitelik bir **ShapeType**değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| ana | ShapeTypeana öğe olup olmadığını belirler. | 

              **Açıklamalar**

              **ShapeType****Shape** öğesiyle aynıdır, ancak başka bir **ShapeType** öğesine başvuramaz.

bir **Shape** öğesi bir **ShapeType**başvuru yaptığında, **Shape****ShapeType**içinde önceden belirtilmiş olan bazı özellikleri çoğaltabilir. Böyle durumlarda, **Shape** öznitelikleri, **ShapeType**geçersiz kılar.

              **Type** özniteliği **ShapeType**ile kullanılamaz.

CSS konumlandırma öznitelikleri (**Üst**, **Sol**vb.) **ShapeType****Şekil** geçirilmiyor.

Bu öğeyi kullanmak için belirli bir [kimliği](id-attribute--vml.html) özniteliğine sahip bir **ShapeType** oluşturun. Ardından bir **Şekil** oluşturun ve **Type** özniteliğiyle **ShapeType** başvurun. Daha fazla bilgi için [Tür](type-attribute--shape--vml.html) özniteliğine bakın.

---

## msdn online vml skew element
`msdn-online-vml-skew-element.md`

					

					

Şekil için bir dengesizlik tanımlar.

Aşağıdaki öznitelikler bir dengesizliği değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Ext](ext-attribute--skew--vml.html) | Eğme işleminin görüntülenme şeklini tanımlar. | 
| [Kimliği](id-attribute--skew--vml.html) | Dengesizlik için benzersiz bir tanımlayıcı tanımlar. | 
| [Matris](matrix-attribute--skew--vml.html) | Dengesizlik için perspektif dönüşümünü tanımlar. | 
| [Uzaklık](offset-attribute--skew--vml.html) | Dengesizlik uzaklığını tanımlar. | 
| ['da](on-attribute--skew--vml.html) | Eğme işleminin görüntülenip görüntülenmeyeceğini belirler. | 
| [Kaynak](origin-attribute--skew--vml.html) | Bir dengesizlik kaynağını belirler. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Ayrıca, [Matris](matrix-attribute--skew--vml.html) ve [Açık](on-attribute--skew--vml.html) öznitelikleri **True**olarak ayarlanmalıdır.

Aşağıda, dengesizlik oluşturmak için gereken en düşük kod yer almaktadır.

```
   <v:rect
   fillcolor="green"
   style="position:relative;top:1;left:1;width:50;height:50">
   <o:skew on="t" matrix="1,-0.5,0,0.75,0,0"/>
   </v:rect>
```
              **Eğme** öğesi, VML için Microsoft Office Uzantısıdır.

              **Örnekleri**

---

## msdn online vml stroke element
`msdn-online-vml-stroke-element.md`

					

					

Şekil için bir vuruş tanımlar.

Aşağıdaki öznitelikler bir vuruşu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| AltHRef | Bir vuruş için alternatif başvuru belirtir. | 
| [Renk](color-attribute--stroke--vml.html) | Bir vuruşun rengini tanımlar. | 
| [Color2](color2-attribute--stroke--vml.html) | Vuruş için ikinci bir renk tanımlar. | 
| [DashStyle](msdn-online-vml-dashstyle-attribute.html) | Bir vuruş için nokta ve tire desenini belirtir. | 
| [EndArrow](msdn-online-vml-endarrow-attribute.html) | Bir vuruşun sonu için bir ok ucu stili tanımlar. | 
| [EndArrowLength](msdn-online-vml-endarrowlength-attribute.html) | Bir vuruşun sonu için ok ucu uzunluğunu tanımlar. | 
| [EndArrowWidth](msdn-online-vml-endarrowwidth-attribute.html) | Bir vuruşun sonu için ok ucu genişliği tanımlar. | 
| [EndCap](msdn-online-vml-endcap-attribute.html) | Bir vuruşun sonu için cap stilini tanımlar. | 
| FillType | Bir vuruşun arka planı için kullanılan dolgu türünü tanımlar. | 
| [HRef](https://learn.microsoft.com/tr-tr/previous-versions/windows/internet-explorer/ie-developer/platform-apis/bb229431(v=vs.85)) | Vuruş için özgün görüntünün URL'sini tanımlar. | 
| [Kimliği](id-attribute--stroke--vml.html) | Vuruş için benzersiz bir tanımlayıcı tanımlar. | 
| [ImageAlignShape](msdn-online-vml-imagealignshape-attribute.html) | Vuruş görüntüsünün hizalamasını belirler. | 
| [ImageAspect](msdn-online-vml-imageaspect-attribute.html) | Vuruş görüntüsü en boy oranının nasıl korunacağını tanımlar. | 
| [ImageSize](msdn-online-vml-imagesize-attribute.html) | Vuruş için görüntünün boyutunu tanımlar. | 
| [JoinStyle](msdn-online-vml-joinstyle-attribute.html) | Bir çok çizginin birleştirme stilini tanımlar. | 
| LineStyle | Bir vuruşun çizgi stilini tanımlar. | 
| [MiterLimit](msdn-online-vml-miterlimit-attribute.html) | Bir sicim ekleminin düzgünlüğünü tanımlar. | 
| ['da](on-attribute--stroke--vml.html) | Vuruşun görüntülenip görüntülenmeyeceğini belirler. | 
| [Opaklık](opacity-attribute--stroke--vml.html) | Bir vuruşun saydamlık miktarını tanımlar. | 
| [Src](src-attribute--stroke--vml.html) | Kontur dolgusu için yüklenecek kaynak görüntüyü tanımlar. | 
| StartArrow | Bir vuruşun başlangıcı için ok başını tanımlar. | 
| StartArrowLength | Bir vuruşun başlangıcı için ok ucu uzunluğunu tanımlar. | 
| StartArrowWidth | Bir vuruşun başlangıcı için ok ucu genişliğini tanımlar. | 
| [Başlık](title-attribute--stroke--vml.html) | Bir vuruşun başlığını tanımlar. | 
| [Ağırlık](msdn-online-vml-weight-attribute.html) | Bir vuruşun kalınlığını tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Aşağıdaki kod, **Stroke** öğesinin bir satırı değiştirmek için nasıl kullanılabileceğini gösterir.

```
   <v:line
   to="300pt,50pt" from="50pt,50pt">
   <v:stroke weight="50pt" color="red" linestyle="ThickThin"/>
   </v:line>
```
              **Örnekleri**

---

## msdn online vml textbox element
`msdn-online-vml-textbox-element.md`

					

					

Şekil için metin kutusu tanımlar.

Aşağıdaki öznitelikler bir metin kutusunu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Yön](msdn-online-vml-direction-attribute.html) | Metnin yönünü tanımlar. | 
| [Kimliği](id-attribute--textbox--vml.html) | Metin kutusu için benzersiz bir tanımlayıcı tanımlar. | 
| [Inset](msdn-online-vml-inset-attribute.html) | Metin kutusu metni için iç kenar boşluğu değerlerini belirtir. | 
| InsetMode | Bir uygulamanın özel giriş değerlerine nasıl izin verileceğini tanımlar. | 
| [Düzen Akışı](msdn-online-vml-layout-flow-attribute.html) | Metin kutusundaki metnin akışını belirler. | 
| MSO-Direction-Alt | Metin kutularındaki metinler için alternatif yol tariflerini tanımlar. | 
| MSO Şekli Metne Sığdır | Şeklin metne sığacak şekilde uzatılıp uzatılmayacağını belirler. | 
| MSO Metni Şekle Sığdır | Metnin şekle sığacak şekilde uzatılıp uzatılmayacağını belirler. | 
| MSO-Layout-Flow-Alt | Metin kutusundaki metin için alternatif düzen akışını tanımlar. | 
| MSO Sonraki Metin Kutusu | Serideki sonraki metin kutusunu belirtir. | 
| MSO Döndürme | Metnin döndürülmüş bir şekille döndürülip döndürülmeyeceğini belirler. | 
| MSO Metin Ölçeği | Metni şekillere sığdırmak için ölçeklendirme faktörünü tanımlar. | 
| [SingleClick](msdn-online-vml-singleclick-attribute.html) | Tek tıklamayla metnin seçilebilir olup olmadığını belirler. | 
| [V Metin Bağlantısı](msdn-online-vml-v-text-anchor-attribute.html) | Metin kutusundaki metnin dikey tutturma işlemini tanımlar. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Metin kutusu oluşturmak için gereken en düşük kod aşağıdadır.

```
   <v:oval strokecolor="red" fillcolor="yellow
   style="position:relative;top:50;left:50;width:75;height:50">
   <v:textbox>VML</v:textbox>
   </v:oval>
```
Metin kutusunda görüntülenen metnin TextBox etiketleriyle çevrelendiğini unutmayın. Etiketlerin içindeki metin normal HTML etiketleriyle değiştirilebilir.

              **Örnek**

---

## msdn online vml textpath element
`msdn-online-vml-textpath-element.md`

					

					

Şeklin metin yolunu tanımlar.

Aşağıdaki öznitelikler bir metin yolunu değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [FitPath](msdn-online-vml-fitpath-attribute.html) | Metnin şeklin yoluna uygun olup olmadığını tanımlar. | 
| [FitShape](msdn-online-vml-fitshape-attribute.html) | Metnin şekil sınırlarına uygun olup olmadığını tanımlar. | 
| [Yazı Tipi Ailesi](msdn-online-vml-font-family-attribute.html) | Metnin yazı tipi ailesini belirtir. | 
| Yazı Tipi Boyutu | Metnin yazı tipi boyutunu belirtir. | 
| Yazı Tipi Stili | Metnin yazı tipi stilini belirtir. | 
| [Font-Variant](msdn-online-vml-font-variant-attribute.html) | Metnin yazı tipi değişkenini belirtir. | 
| Yazı Tipi Kalınlığı | Metnin yazı tipi kalınlığını belirtir. | 
| [Yazı Tipi](msdn-online-vml-font-attribute.html) | Metnin bileşik yazı tipi değerini belirtir. | 
| MSO-Metin Gölgesi | Metne gölge uygulanıp uygulanmadığını tanımlar. | 
| ['da](on-attribute--textpath--vml.html) | Metnin görüntülenip görüntülenmeyeceğini tanımlar. | 
| dize | Metin dizesini tanımlar. | 
| [Metin Dekorasyonu](msdn-online-vml-text-decoration-attribute.html) | Metnin metin süslemesini tanımlar. | 
| [Kırpma](msdn-online-vml-trim-attribute.html) | Metnin üstünde ve altında fazladan boşluk kaldırılıp kaldırılmayacağını tanımlar. | 
| [V-Rotate-Letters](msdn-online-vml-v-rotate-letters-attribute.html) | Metnin harflerinin döndürülmüş olup olmadığını belirler. | 
| [V-Same-Letter-Heights](msdn-online-vml-v-same-letter-heights-attribute.html) | Tüm harflerin aynı yüksekliğe sahip olup olmayacağını belirler. | 
| [Metin Hizalama](msdn-online-vml-v-text-align-attribute.html) | Metnin hizalamasını tanımlar. | 
| [V-Metin Aralığı](msdn-online-vml-v-text-kern-attribute.html) | Aralığın açık olup olmadığını belirler. | 
| V-Metin Ters | Satırların düzen sırasının ters çevrilip çevrilmeyeceğini belirler. | 
| V-Metin Aralığı Modu | Harf geçirgenlik modunu tanımlar. | 
| [Metin Aralığı](msdn-online-vml-v-text-spacing-attribute.html) | Metin için aralık miktarını tanımlar. | 
| XScale | Şekil yolu yerine düz metin yolunun kullanılıp kullanılmayacağını belirler. | 

              **Açıklamalar**

Bu öğe bir [Shape](shape-element--vml.html) öğesi içinde tanımlanmalıdır.

Normal dolgu, dize ve stil özniteliklerine ek olarak, [Path](msdn-online-vml-path-element.html)[TextPathOK](msdn-online-vml-textpathok-attribute.html) özniteliği **True** olarak, TextPath'in [ özniteliği de metin yolunda metin görüntülemek için ](on-attribute--textpath--vml.html)**True** olarak ayarlanmalıdır.

Bir yolda metin görüntülemek için gereken en düşük kod aşağıdadır.

```
   <v:line from="50 200" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```
              **Örnekleri**

- Basit TextPath Örneği 
- 
              [Dinamik TextPath Yazı Biçimi Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264042(v=vs.85))
- 
              [Dinamik TextPath Eğrisi Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264041(v=vs.85))

---

## msdn online vml vmlframe element
`msdn-online-vml-vmlframe-element.md`

					

					

Dış şekil için çerçeve tanımlar.

Aşağıdaki öznitelikler bir çerçeveyi değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Clip](msdn-online-vml-clip-attribute.html) | Görüntünün kırpılıp kırpılmayacağını belirler. | 
| [Kimliği](id-attribute--vmlframe--vml.html) | Çerçeve için benzersiz bir tanımlayıcı tanımlar. | 
| [Kaynak](origin-attribute--vmlframe--vml.html) | Çerçevenin kaynağını belirtir. | 
| [Boyutu](size-attribute--vmlframe.html) | Çerçevenin boyutunu belirtir. | 
| [Src](src-attribute--vmlframe--vml.html) | Çerçevede görüntülenecek verilerin kaynağını belirtir. | 
| [Stili](msdn-online-vml-style-attribute.html) | Çerçeveyi konumlandırmak için kullanılabilecek normal CSS stillerini tanımlar. | 

              **Açıklamalar**

Çerçevede görüntülenecek kaynak veriler aynı Web sayfasında bulunabilir veya başka bir sayfanın parçası olabilir. Betik oluşturma aracılığıyla kaynak dinamik olarak değiştirilebilir ve görüntü özellikleri değiştirilebilir.

              **VMLFrame** içindeki nesneler "yakınlaştırma ölçeklendirilir." Diğer bir ifadeyle, satır ağırlıklarının, gölge uzaklıklarının ve metin alanının tümü orantılı olarak ölçeklendirildiği meta dosyalar gibi ölçeklendirilirler. Bu, nesne boyutunun ve konumunun orantılı olarak ölçeklendirildiği, ancak çizgi, gölge vb. ölçeklendirilmediği bir gruptan farklıdır.

Aşağıda, bir görüntüyü çerçeveye yüklemek için gereken en düşük kod yer alır.

```
   <v:vmlframe
     style="top:1;left:1;width:50;height:50">
     src="external.vml#rect01"/>
   </v:vmlframe>
```
Dosya dış ise, bir XML dosyası olmalıdır. Aşağıdaki kod, tanımlanabilir bir şekil içermesi gereken bir dış kaynak dosyası belirtmek için gereken en düşük koddur. Bu örnek, bit eşlem görüntüleyen bir görüntü şekli içerir.

```
   <xml xmlns:v = "urn:schemas-microsoft-com:vml">
   <v:image id="rect01"
     style="height:100;width:100;top:50;left:50">
     src="kids.jpg">
   </v:rect>
   </xml>
```

VML'nin yayın öncesi sürümlerinde, bu öğe VMLCanvas olarak adlandırıldı.

              **Örnekleri**

---

## shape element :: vml
`shape-element--vml.md`

					

					

Bir şekli tanımlamak için kullanılan üst düzey öğe.

Aşağıdaki öznitelikler şekli değiştirir.

| Öznitelik | Açıklama | 
|---|---|
| [Adj](adj-attribute.html) | Bir formül için değerleri tanımlamak için kullanılan ayarlama değerini belirtir. | 
| allowInCell | Bir şeklin tabloya yerleştirilip yerleştirilemeyeceğini belirler. | 
| allowOverlap | Bir şeklin diğer şekillerle çakışabileceğini belirler. | 
| alt | Grafik yerine görüntülenecek alternatif metni tanımlar. | 
| [BorderBottomColor](msdn-online-vml-borderbottomcolor-attribute.html) | Satır içi şeklin alt kenarlık rengi. | 
| [BorderLeftColor](msdn-online-vml-borderleftcolor-attribute.html) | Satır içi şeklin sol kenarlık rengi. | 
| [BorderRightColor](msdn-online-vml-borderrightcolor-attribute.html) | Satır içi şeklin sağ kenarlık rengi. | 
| BorderTopColor | Satır içi şeklin üst kenarlık rengi. | 
| Madde İşareti | Şeklin grafik madde işareti olup olmadığını belirler. | 
| [Düğmesi](msdn-online-vml-button-attribute.html) | Şeklin düğme olarak işlenip işlenmeyeceğini belirler. | 
| [BWMode](msdn-online-vml-bwmode-attribute.html) | Bir şeklin siyah beyaz çıkış cihazları için nasıl işleneceğini belirler. | 
| [BWNormal](msdn-online-vml-bwnormal-attribute.html) | Normal siyah beyaz çıkış cihazları için siyah beyaz modunu tanımlar. | 
| [BWPure](msdn-online-vml-bwpure-attribute.html) | Saf siyah beyaz çıkış cihazları için siyah beyaz modunu tanımlar. | 
| [Sınıfı](msdn-online-vml-class-attribute.html) | CSS stilinin tanımına başvurur. | 
| [ConnectorType](msdn-online-vml-connectortype-attribute.html) | Şekilleri birleştirmek için kullanılan bağlayıcı türünü gösterir. | 
| [CoordOrig](msdn-online-vml-coordorigin-attribute.html) | Şekli sınırlayan dikdörtgenin koordinat birimi kaynağını belirtir. | 
| CoordSize | Bir şekli sınırlayan dikdörtgenin yatay ve dikey birimlerini belirtir. | 
| [DoubleClickNotify](msdn-online-vml-doubleclicknotify-attribute.html) | Şekle çift tıklandığında bir olay iletisi gönderir. | 
| FillColor | Şeklin kapalı yolunu dolduran fırça rengini tanımlar. | 
| [Doldurulmuş](msdn-online-vml-filled-attribute.html) | Kapalı yolun doldurulup doldurulmayacağını belirler. | 
| [Çevirme](msdn-online-vml-flip-attribute.html) | Şeklin yönünü değiştirir. | 
| [ForceDash](msdn-online-vml-forcedash-attribute.html) | Bir şeklin çizgisi veya dolgusu olmadığında şekli çizmek için kesikli ana hat kullanılıp kullanılmayacağını belirler. | 
| [Yükseklik](msdn-online-vml-height-attribute.html) | Şeklin yüksekliğini belirtir. | 
| [İk](msdn-online-vml-hr-attribute.html) | Şeklin yatay bir kural olduğunu belirtir. | 
| [HRAlign](msdn-online-vml-hralign-attribute.html) | Yatay kuralın hizalamasını tanımlar. | 
| [HRef](href-attribute--shape--vml.html) | Şeklin URL'sini tanımlar. Şekle tıklandığında tarayıcı URL'yi yükler. | 
| hrheight | Yatay kuralın kalınlığını tanımlar. | 
| [HRNoShade](msdn-online-vml-hrnoshade-attribute.html) | Yatay bir kuralın 3-B gölgelendirme ile görüntülenip görüntülenmeyeceğini belirler. | 
| HRPct | Yatay kuralın uzunluğunu sayfa genişliğinin yüzdesi olarak tanımlar. | 
| hrstd | Şeklin standart bir yatay kural olup olmadığını belirler. | 
| [HRWidth](msdn-online-vml-hrwidth-attribute.html) | Yatay kuralın uzunluğunu tanımlar. | 
| [Kimliği](id-attribute--vml.html) | Bir öğe için benzersiz bir tanımlayıcı sağlar. | 
| Sol | Şeklin belge akışında solundaki öğeye göre konumunu belirler. | 
| [Kenar Boşluğu-Alt](msdn-online-vml-margin-bottom-attribute.html) | Şeklin yer işaretine göre dikdörtgen içeren alt kenarını belirtir. | 
| [Kenar Boşluğu-Sol](msdn-online-vml-margin-left-attribute.html) | Şeklin sol kenarını şekil tutturucusunun göreli dikdörtgenini içerir. | 
| Sağ Kenar Boşluğu | Şeklin yer işaretine göre dikdörtgen içeren sağ kenarını belirtir. | 
| kenar boşluğu üst | Şeklin yer işaretine göre dikdörtgen içeren üst kenarını belirtir. | 
| MSO-Konum-Yatay | Microsoft Word'deki nesneler için yatay konumlandırma verilerini belirtir. | 
| MSO-Position-Horizontal-Relative | Microsoft Word'deki nesneler için göreli yatay konum verilerini belirtir. | 
| MSO-Position-Vertical | Microsoft Word'deki nesneler için dikey konum verilerini belirtir. | 
| [MSO-Position-Vertical-Relative](msdn-online-vml-mso-position-vertical-relative-attribute.html) | Microsoft Word'deki nesneler için göreli dikey konum verilerini belirtir. | 
| MSO Kaydırma-Uzaklık-Alt | Şeklin alt tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. | 
| [MSO Kaydırma-Uzaklık-Sol](msdn-online-vml-mso-wrap-distance-left-attribute.html) | Şeklin sol tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. | 
| [MSO Kaydırma-Uzaklık-Sağ](msdn-online-vml-mso-wrap-distance-right-attribute.html) | Şeklin sağ tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. | 
| [MSO-Wrap-Distance-Top](msdn-online-vml-mso-wrap-distance-top-attribute.html) | Şeklin üst kısmından çevresinde kaydıran metne olan uzaklığı tanımlar. | 
| [MSO Kaydırma-Düzenleme](msdn-online-vml-mso-wrap-edited-attribute.html) | Sarmalama koordinatlarının kullanıcı tarafından özelleştirilip özelleştirildiğini belirler. | 
| MSO Kaydırma Modu | Metin için kaydırma modunu tanımlar. | 
| OLEIcon | Bir OLE nesnesinin simge olarak görüntülenip görüntülenmeyeceğini belirler. | 
| [OnEd](msdn-online-vml-oned-attribute.html) | Şeklin ek tutamaçlarının gizlenip gizlenmeyeceğini belirler. | 
| OnMouseOver | Şekil için fare olayını tetikler. | 
| [Yol](msdn-online-vml-path-attribute.html) | Şeklin kenarlarını oluşturan çizgiyi belirtir. | 
| [Konum](position-attribute--shape--vml.html) | Bir öğeyi yerleştirmek için kullanılan konumlandırma türünü tanımlar. | 
| [PreferRelative](msdn-online-vml-preferrelative-attribute.html) | Nesnenin özgün boyutunun yeniden biçimlendirildikten sonra kaydedilip kaydedilmeyeceğini belirler. | 
| yazdırma | Şeklin yazdırılıp yazdırılmayacağını belirler. | 
| ReGroupID | Şekil için önceki bir grubu tanımlar. | 
| [RelativePosition](msdn-online-vml-relativeposition-attribute.html) | Nesne için göreli bir konum tanımlar. | 
| [Döndürme](rotation-attribute--shape--vml.html) | Şeklin döndürülmüş olduğu açıyı tanımlar. | 
| ruleInitiator | Bir kural altyapısının kullanılıp kullanılmayacağını belirler. | 
| [RuleProxy](msdn-online-vml-ruleproxy-attribute.html) | Kural altyapısı için bir ara sunucu kullanılıp kullanılmayacağını belirler. | 
| [Spt](msdn-online-vml-spt-attribute.html) | Şekil türlerini tanımlamak için Microsoft Office tarafından dahili olarak kullanılan bir sayıyı tanımlar. | 
| [StrokeColor](msdn-online-vml-strokecolor-attribute.html) | Şeklin yolunu konturlayan fırça rengini tanımlar. | 
| [Vuruşlu](msdn-online-vml-stroked-attribute.html) | Yola vuruş yapılıp yapılmayacağını tanımlar. | 
| [StrokeWeight](msdn-online-vml-strokeweight-attribute.html) | Bir şeklin yolunu konturlayan fırça kalınlığını tanımlar. | 
| TableLimits | Tablodaki her satır için en düşük yükseklik değerlerinin listesi. | 
| TableProperties | Tablo özelliklerini belirler. | 
| hedef | URL'nin görüntüleneceği çerçeveyi veya pencereyi tanımlar. | 
| [Başlık](title-attribute--shape--vml.html) | Fare işaretçisi şeklin üzerine geldiğinde görüntülenen metni tanımlar. | 
| üst | Sayfanın akışında şeklin üzerindeki öğeye göre konumunu tanımlar. | 
| [Tür](type-attribute--shape--vml.html) | [ShapeType](msdn-online-vml-shapetype-element.html)öğesinin kimliğine bir başvuru tanımlar. | 
| UserDrawn | Kullanıcının şekli asıl slayda ekleyip eklemediğini belirler. | 
| UserHidden | Bir betik bağlantı noktasının gizlenip gizlenmeyeceğini belirler. | 
| [Görünürlük](msdn-online-vml-visibility-attribute.html) | Şeklin görüntülenip görüntülenmeyeceğini belirler. | 
| [Genişlik](msdn-online-vml-width-attribute.html) | Şeklin genişliğini tanımlar. | 
| [WrapCoords](msdn-online-vml-wrapcoords-attribute.html) | Şekli çevreleyen sınırlayıcı çokgeni tanımlar. | 
| Z Dizini | Çakışan şekillerin görüntüleme sırasını belirler. | 

              **Açıklamalar**

Bu öğe kendi başına veya bir [Grubu](msdn-online-vml-group-element.html) öğesi içinde görünebilir.

Aşağıda, bir şekil oluşturmak için gereken en düşük kod yer alır. 
              **FillColor**, **Position**, **Top**, **Left**, **Width**, **Height** ve **Path** özniteliklerini tanımlamanız gerekir; aksi takdirde şekil işlenmez.

```
   <v:shape
   fillcolor="green"
   style="position:relative;top:1;left:1;width:200;height:200"
   path = "m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
Ayrıca, VML ve Microsoft Office Uzantıları için doğru şemaları almak için web sayfanızın [ HTML](https://msdn.microsoft.com/library/ms535255(v=VS.85).aspx) öğesine aşağıdaki kodu yerleştirmeniz gerekir. Office Uzantılarını kullanmıyorsanız, ikinci şemayı atlayabilirsiniz.

```
xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
```
VML ve Microsoft Office Uzantıları'nın davranışını kaydetmek için [ STYLE](https://developer.mozilla.org/docs/Web/HTML/Element/style) öğenizde de aşağıdakilere sahip olmanız gerekir. Office Uzantılarını kullanmıyorsanız, ikinci davranış tanımını atlayabilirsiniz.

```
v\:* { behavior: url(#default#VML); display:inline-block}
o\:* { behavior: url(#default#VML); }
```
Geçerli Alt Öğeleri

Aşağıda Shape'in alt öğeleri verilmiştir.

| Öğe | Açıklama | 
|---|---|
| [Belirtme Çizgisi](msdn-online-vml-callout-element.html) | Bir şekil için açıklama balonu tanımlar. | 
| [Ekstrüzyon](msdn-online-vml-extrusion-element.html) | Şekil için ekstrüzyon tanımlar. | 
| doldurma | Şekil için dolgu tanımlar. | 
| [Formüller](msdn-online-vml-formulas-element.html) | Bir şeklin formüllerini tanımlar. | 
| [Tanıtıcıları](msdn-online-vml-handles-element.html) | Şeklin tanıtıcılarını tanımlar. | 
| imagedata | Bir şekil için görüntü verilerini tanımlar. | 
| [
              ](msdn-online-vml-locks-element.html)Kilitler | Şekil için bir kilit tanımlar. | 
| [Yol](msdn-online-vml-path-element.html) | Şeklin yolunu tanımlar. | 
| gölge | Bir şekil için gölge tanımlar. | 
| [Eğme](msdn-online-vml-skew-element.html) | Şekil için bir dengesizlik tanımlar. | 
| [Vuruş](msdn-online-vml-stroke-element.html) | Şekil için bir vuruş tanımlar. | 
| TextBox | Şekil için bir metin kutusu tanımlar. | 
| TextPath | Şeklin metin yolunu tanımlar. | 

Diğer Öğeleri

Aşağıdaki üst düzey öğeler Shape ile çalışır.

| Öğe | Açıklama | 
|---|---|
| [Grup](msdn-online-vml-group-element.html) | Bir şekil grubunu tanımlar. | 
| [ShapeType](msdn-online-vml-shapetype-element.html) | Şekiller için bir şablon tanımlar. | 
| VMLFrame | Dış şekil için çerçeve tanımlar. | 

Önceden Tanımlanmış Şekiller

Önceden tanımlanmış şekiller, bazılarında ek öznitelikler olması dışında normal şekillerle aynıdır. Aşağıdaki şekiller önceden tanımlanmıştır.

| Öğe | Açıklama | 
|---|---|
| [
              ](msdn-online-vml-rect-element.html) | Bir şekil için dikdörtgen tanımlar. | 
| RoundRect | Şekil için yuvarlak bir düzeltme tanımlar. | 
| [Satır](msdn-online-vml-line-element.html) | Şekil için bir çizgi tanımlar. | 
| [Çok Çizgili](msdn-online-vml-polyline-element.html) | Şekil için bir çok çizgi tanımlar. | 
| [Oval](msdn-online-vml-oval-element.html) | Bir şekil için oval tanımlar. | 
| [Resim](msdn-online-vml-image-element.html) | Şekil için bir görüntü tanımlar. | 
| Eğri | Bir şekil için eğri tanımlar. | 
| [Arc](msdn-online-vml-arc-element.html) | Bir şekil için yay tanımlar. | 

              **Ayrıca Bkz.**

              **Örnek**

Aşağıdaki kod örnek bir VML Web sayfasından oluşur:

```
<HTML xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office">
<HEAD>
<STYLE>
v\:* { behavior: url(#default#VML);}
o\:* { behavior: url(#default#VML);}
</STYLE>
<TITLE>VML Sample</TITLE>
</HEAD>
<BODY>
   <v:shape
   fillcolor="green"
   style="position:relative;top:1;left:1;width:200;height:200"
   path = "m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
</BODY>
</HTML>
```

---

## id attribute :: vml
`id-attribute--vml.md`

					

					

Bir öğe için benzersiz bir tanımlayıcı sağlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

Tüm VML öğeleri.

etiket sözdizimi

              <v: *öğeadı* id=" *idname* ">

              **Betik Sözdizimi**

              *öğeadı* .id =" *idname* "

              *ifadesi*=*öğeadı*.id

              **Açıklamalar**

Belirli bir öğeye başvurmak için **kimliği** kullanın. Bir şekil oluşturup bir kimlik verdiğinizde, öğesini işlemek istediğinizde kimlik adını kullanabilirsiniz.

              [ShapeType](msdn-online-vml-shapetype-element.html) öğesini kullanmak için **kimliği** gereklidir.

Microsoft Office tarafından VML oluşturulduğunda, şekle bir nesne modeli adı atanırsa **kimliği** bu ada ayarlanır. Nesne modeli adı ayarlanmadıysa, ad *Spid* (iç şekil kimliği) ve bir ön ek (şekil için S, ana şekil için M, şekil türü için T) kullanılarak oluşturulur.

VML Standart Özniteliği .

              **Örnek**

Şeklin özniteliklerini değiştirmek için önce şekle bir kimlik vermelisiniz; örneğin, "myrect".

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
```
   myrect.style.width = 80
   myrect.style.height = 80
   myrect.fillColor = "green"
```
              [Kimlik Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/office/developer/speech-technologies/ms872141(v=msdn.10)#example). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## adj attribute
`adj-attribute.md`

					

					

Bir formül için değerleri tanımlamak için kullanılan ayarlama değerini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* adj=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .adj="*ifadesi*"

.adj* ifade=*öğesi

              **Açıklamalar**

              **Adj**, formül için ayarlanabilir noktalar sağlamak için kullanılır. Etiketlerde kullanılırsa, **Adj** en fazla 8 değerden oluşan virgülle ayrılmış bir dizedir. Bazı değerler atlanabilir. Örneğin, "0,1,2,,4,5,7" geçerli bir dize olabilir, ancak dördüncü ve yedinci öğelerin değerleri olmaz (öğeler 0'dan başlayarak sayılır).

              **Adj** betik oluşturma için [IVgAdjustments](msdn-online-vml-ivgadjustments-data-type.html) veri türünü kullanır.

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Ayarlamalarla basit bir kare oluşturulur. İlk olarak **Adj** dizesi sekiz ayarlama değeri tanımlamak için oluşturulur. Ardından her ayarlama değerine sekiz formülden biri tarafından başvurulur ve her ayarlama değeri bir sayı işareti (#) simgesiyle gösterilir. Son olarak yol, formüllere başvuran bir dize tarafından tanımlanır ve her formül "at" işareti (@) simgesiyle önlenmiş olur.

```
   <v:shape id="rect01" type="#myshape"
   fillcolor="red" strokecolor="red"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:30;left:30;width:20;height:20"
   adj="1, 1, 1, 200, 200, 200, 200, 1">
   <v:path v="m @0,@1 l @2,@3, @4,@5, @6,@7 x e"/>
   <v:formulas>
   <v:f eqn="val #0"/>
   <v:f eqn="val #1"/>
   <v:f eqn="val #2"/>
   <v:f eqn="val #3"/>
   <v:f eqn="val #4"/>
   <v:f eqn="val #5"/>
   <v:f eqn="val #6"/>
   <v:f eqn="val #7"/>
   </v:formulas>
   </v:shape>
```
              [Adj Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229662(v=vs.85)) (Microsoft Internet Explorer 5 veya üzeri gerektirir.)

---

## althref attribute :: fill :: vml
`althref-attribute--fill--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines an alternate reference for an image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* o:althref=" *expression* ">

**Script Syntax**

*element* .althref="*expression*"

*expression*=*element*.althref

**Remarks**

Supports preservation of PICT data through HTML roundtripping. On HTML write, the alternate representation (the original PICT data if the file originated from the Apple Macintosh) is saved. On HTML read, **AltHRef** is favored over **Src**.

*Microsoft Office Extensions Attribute*

**Example**

The fill of the shape has an **AltHRef** that points to a file named myimage.gif.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill o:althref="myimage.gif"/>
   </v:shape>
```

---

## althref attribute :: imagedata :: vml
`althref-attribute--imagedata--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies an alternate reference for an image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* o:althref=" *expression* ">

**Script Syntax**

*element* .althref="*expression*"

*expression*=*element*.althref

**Remarks**

Supports preservation of PICT data through HTML roundtripping. On HTML write, the alternate representation (that is, the original PICT data if the file originated from the Macintosh) is saved. On an HTML read, **AltHRef** is favored over **Src**.

*Microsoft Office Extensions Attribute*

---

## althref attribute :: stroke :: vml
`althref-attribute--stroke--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies an alternate reference for an image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* o:althref=" *expression* ">

**Script Syntax**

*element* .althref="*expression*"

*expression*=*element*.althref

**Remarks**

Supports preservation of PICT data through HTML roundtripping. On HTML write, the alternate representation (i.e., the original PICT data if the file originated from the Macintosh) is saved. On HTML read, **AltHRef** is favored over **Src**.

*Microsoft Office Extensions Attribute*

**Example**

The stroke of the shape has an **AltHRef** that points to a file named myimage.gif.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200,200, 200, 200,1 x e">
   <v:stroke o:althref="myimage.gif"/>
   </v:shape>
```

---

## angle attribute :: callout :: vml
`angle-attribute--callout--vml.md`

					

					

Açıklama balonunun şeklin sınırlayıcı kutusuna göre yaptığı açıyı tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* angle=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- Herhangi bir
- 
              **30**
- 
              **45**
- 
              **60**
- 
              **90**

Microsoft Office Uzantıları Özniteliği

---

## angle attribute :: fill :: vml
`angle-attribute--fill--vml.md`

					

					

Gradyan dolgunun açısını tanımlar. Okuma/yazma. VgAngle [.](msdn-online-vml-vgangleindegrees-data-type.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* angle=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .angle="*ifadesi*"

              *ifade*=*öğesi*.angle

              **Açıklamalar**

Gradyan vektörü, harmanlama yönünün vektörüne bir renkten diğerine diktir. Varsayılan değer, soldan sağa yatay bir vektör olan 0 (sıfır) derecedir. Pozitif açılarda gradyan saat yönünün tersine döndürülür.

VML Standart Özniteliği

              **Örnek**

Şeklin dolgusu, maviden kırmızıya 45 derecelik bir açıyla çalışan iki renkten oluşan bir gradyandan oluşur. Kırmızı sol üst köşede, mavi ise sağ alt köşede olacak.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="gradient" color="blue" color2="red" angle="45"/>
   </v:shape>
```

---

## color attribute :: extrusion :: vml
`color-attribute--extrusion--vml.md`

					

					

Ekstrüzyon yüzlerinin rengini tanımlar. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* color=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color="*ifadesi*"

.color* ifadesi=*öğesi

              **Açıklamalar**

Bu öznitelik yalnızca [ColorMode](msdn-online-vml-colormode-attribute.html) değeri özel olduğunda kullanılır.

Microsoft Office Uzantıları Özniteliği

---

## color attribute :: fill :: vml
`color-attribute--fill--vml.md`

					

					

Dolgunun rengini tanımlar. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color="*ifadesi*"

.color* ifadesi=*öğesi

              **Açıklamalar**

Şeklin **FillColor** özniteliğini geçersiz kılar. Varsayılan değer beyaz değeridir.

VML Standart Özniteliği

              **Örnek**

Şeklin dolgu rengi yeşildir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill color="green"/>
   </v:shape>
```

---

## color attribute :: shadow :: vml
`color-attribute--shadow--vml.md`

					

					

Gölgenin rengini tanımlar. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color="*ifadesi*"

.color* ifadesi=*öğesi

              **Açıklamalar**

Gölgenin rengini ayarlamak veya almak için color özniteliğini kullanın.

VML Standart Özniteliği

              **Örnek**

Gölge yeşil.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" color="green"/>
   </v:shape>
```

---

## color attribute :: stroke :: vml
`color-attribute--stroke--vml.md`

					

					

Bir vuruşun rengini tanımlar. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color="*ifadesi*"

.color* ifadesi=*öğesi

              **Açıklamalar**

Şeklin **StrokeColor** özniteliğini geçersiz kılar. Varsayılan değer siyah değeridir.

VML Standart Özniteliği

              **Örnek**

Şeklin **kırmızı**değil, **yeşil**kontur rengi vardır.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke color="green"/>
   </v:shape>
```

---

## color2 attribute :: fill :: vml
`color2-attribute--fill--vml.md`

					

					

Dolgular için ikinci bir renk tanımlar. Okuma/yazma. VgColor [.](msdn-online-vml-ivgcolor.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color2=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color2="*ifadesi*"

.color2* ifadesi=*öğesi

              **Açıklamalar**

Dolgu türü bir desen veya gradyan olduğunda ikinci bir renk kullanılır. Varsayılan değer beyaz değeridir.

VML Standart Özniteliği

              **Örnek**

Şeklin dolgu türü, ön plan dolgusunun kaynak görüntü tarafından tanımlandığı ancak saydam arka planın ikinci renkle tanımlandığı bir desendir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="pattern" color2="green" src="myimage.gif"/>
   </v:shape>
```

---

## color2 attribute :: shadow :: vml
`color2-attribute--shadow--vml.md`

					

					

Gölgenin ikinci rengini tanımlar. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color2=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .color2="*ifadesi*"

.color2* ifadesi=*öğesi

              **Açıklamalar**

Özel gölge efektleri oluşturmak için ikinci bir renk kullanın. İkinci renkler hakkında daha fazla bilgi için [Type](type-attribute--shadow--vml.html) özniteliğine bakın.

VML Standart Özniteliği

              **Örnek**

Gölge, ikinci bir renk için mavi renktedir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" color="green" color2="blue"/>
   </v:shape>
```

---

## color2 attribute :: stroke :: vml
`color2-attribute--stroke--vml.md`

					

					

Vuruşlar için ikinci bir renk tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* color2=" *ifadesi* ">

Betik Söz Dizimi

              *öğesi* .color2="*ifadesi*"

.color2* ifadesi=*öğesi

              **Açıklamalar**

Bir vuruşun dolgu türü bir desen olduğunda ikinci bir renk kullanılır.

VML Standart Özniteliği

              **Örnek**

Şeklin konturu, dolgunun kaynak görüntü tarafından tanımlandığı ancak saydam arka planın ikinci renkle tanımlandığı bir desen dolgusudur.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke filltype="pattern" width="5pt" src="cylinder.gif" color2="green"/>
   </v:shape>
```

---

## detectmouseclick attribute :: fill :: vml
`detectmouseclick-attribute--fill--vml.md`

					

					

Fare tıklaması algılanıp algılanamadıyacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:detectmouseclick=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .detectmouseclick="*ifadesi*"

              *ifadesi*=*öğesi*.detectmouseclick

              **Açıklamalar**

Şekiller HTML'ye kaydedildiğinde dolgu üzerinde fare tıklaması algılamasını depolamak için kullanılır.

Microsoft Office Uzantıları Özniteliği

---

## detectmouseclick attribute :: imagedata :: vml
`detectmouseclick-attribute--imagedata--vml.md`

					

					

Fare tıklaması algılanıp algılanmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:detectmouseclick=" *ifadesi* ">

              **Açıklamalar**

False fare tıklama olayı algılanmaz. Varsayılan değer True .

Microsoft Office Uzantıları Özniteliği

---

## ext attribute :: callout :: vml
`ext-attribute--callout--vml.md`

					

					

Belirtme çizgisinin nasıl işlendiğini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* v:ext=" *ifadesi* ">

              **Açıklamalar**

Bu öznitelik, grafik düzenleyicilere **Belirtme Çizgisi** öğesinin nasıl işlendiği hakkında bilgi vermek için kullanılır. Varsayılan değer, **düzenleme**değeridir. Belirli grafik düzenleyiciler için diğer değerler tanımlanabilir.

Microsoft Office Uzantıları Özniteliği

---

## ext attribute :: extrusion :: vml
`ext-attribute--extrusion--vml.md`

					

					

Grafik düzenleyiciler için varsayılan ekstrüzyon davranışını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* v:ext=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .ext="*ifadesi*"

.ext* ifadesi=*öğesi

              **Açıklamalar**

Öğeyi işlemek için bir grafik düzenleyiciye yönerge sağlar. öğeyi işleyemiyorsa bunun yerine bit eşlem gösterimi kullanılmalıdır. Varsayılan değer, görünümdür.

VML Standart Özniteliği

---

## ext attribute :: lock :: vml
`ext-attribute--lock--vml.md`

					

					

Grafik düzenleyici için kilitleme eylemlerinin davranışını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* v:ext=" *ifadesi* ">

              **Açıklamalar**

Bu öznitelik, grafik düzenleyicilere **Lock** öğesinin nasıl işlenmeleri gerektiğini bildirmek için kullanılır. Varsayılan değer, **düzenleme**değeridir. Belirli grafik düzenleyiciler için diğer değerler tanımlanabilir.

Microsoft Office Uzantıları Özniteliği

---

## ext attribute :: skew :: vml
`ext-attribute--skew--vml.md`

					

					

Eğme işleminin görüntülenme şeklini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* v:ext=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .ext="*ifadesi*"

.ext* ifadesi=*öğesi

              **Açıklamalar**

Bu öznitelik, grafik düzenleyicilere **Eğme** öğesinin nasıl işlenmeleri gerektiğini bildirmek için kullanılır. Değerler şunlardır:

- 
              **düzenleme**
- 
              **görünüm**(varsayılan)
- geriye dönük Uyumsuz

Bir uzantı **düzenleme**olarak ayarlanırsa, bir yazılım görüntüleyicisi tarafından yoksayılabilir. 
              **
              **görünüm olarak ayarlanırsa, görüntüleyici bunun yerine bit eşlem gösterimini işlemelidir.

Microsoft Office Uzantıları Özniteliği

---

## from attribute :: curve :: vml
`from-attribute--curve--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the starting point of a curve. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* from=" *expression* ">

**Script Syntax**

*element* .from="*expression*"

*expression*=*element*.from

**Remarks**

Defines the starting point of a cubic bezier curve in the coordinate space of the parent element. If the parent is not a VML element, the default [unit](msdn-online-vml-units.html) is a pixel (but in, cm, mm, pt, pc may also be specified). Default is 0,0.

*VML Standard Attribute*

**Example**

The curve is smiling. It starts at the left and ends at the right. The two control points are situated along the way so as to pull the curve down to give the appearance of a smile.

```
   <v:curve id="mycurve"
   from="10pt,10pt" to="100pt,10pt"
   control1="40pt,10pt" control2="70pt,10pt">
   </v:curve>
```

---

## from attribute :: line :: vml
`from-attribute--line--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the starting point of a line. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* from=" *expression* ">

**Script Syntax**

*element* .from="*expression*"

*expression*=*element*.from

**Remarks**

Defines the starting point of the line in the coordinate space of the parent element.If the parent is not a VML element, the default [unit](msdn-online-vml-units.html) is a pixel (but in, cm, mm, pt, pc may also be specified). Default is 0,0.

*VML Standard Attribute*

**Example**

The line starts at a location 10 points down and 10 points to the right of the top left corner of the parent space.

```
   <v:line id="myline"
   from="10pt,10pt" to="100pt,100pt">
   </v:line>
```

---

## href attribute :: shape :: vml
`href-attribute--shape--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a URL for a shape. When the shape is clicked, the browser will load the URL. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* href=" *expression* ">

**Script Syntax**

*element* .href="*expression*"

*expression*=*element*.href

**Remarks**

The **HRef** attribute is similar to the standard HTML **HRef** attribute of anchors.

Using **HRef** makes it easy to create interesting buttons on a Web page.

*VML Standard Attribute*

**Example**

When the rectangle is clicked, the browser will load the Microsoft Corporation home page.

```
   <v:rect id=myrect fillcolor="red"
   href="https://www.microsoft.com"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
   
```
[HRef Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb229672(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## id attribute :: fill :: vml
`id-attribute--fill--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

A name that provides a unique identifier for a fill. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific fill. Once you have created a fill and given it an ID, you can use the ID name when you want to manipulate the fill.

*VML Standard Attribute*

**Example**

The shape has a fill ID called "myfill".

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill id="myfill"/>
   </v:shape>
```

---

## id attribute :: image :: vml
`id-attribute--image--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a name that provides a unique identifier for an image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific image. Once you have created an image and given it an ID, you can use the ID name when you want to manipulate the image.

**VML Standard Attribute**

**Example**

The shape has an **ImageData** ID called "myimage".

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata id="myimage" src="kids.jpg"/>
   </v:shape>
```

---

## id attribute :: path :: vml
`id-attribute--path--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

A name that provides a unique identifier for a path. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific path. Once you have created a path and given it an ID, you can use the ID name when you want to manipulate the path.

*VML Standard Attribute*

**Example**

The shape has a path ID called "myPath".

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50">
   <v:path id= "myPath" v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```

---

## id attribute :: shadow :: vml
`id-attribute--shadow--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies a name that provides a unique identifier for a shadow. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific shadow. Once you have created a shadow and given it an ID, you can use the ID name when you want to manipulate the shadow.

*VML Standard Attribute*

**Example**

The shape has a shadow ID called "myshadow".

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow id="myshadow" on="True"/>
   </v:shape>
```

---

## id attribute :: skew :: vml
`id-attribute--skew--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a name that provides a unique identifier for a skew. Read/write. **String**.

**Applies To**

**Tag Syntax**

<o: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific skew. Once you have created a skew and given it an ID, you can use the ID name when you want to manipulate the skew.

*Microsoft Office Extensions Attribute*

---

## id attribute :: stroke :: vml
`id-attribute--stroke--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

A name that provides a unique identifier for a stroke. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific stroke. Once you have created a stroke and given it an ID, you can use the ID name when you want to manipulate the stroke.

*VML Standard Attribute*

**Example**

The shape has a stroke ID called "mystroke".

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke id="mystroke"/>
   </v:shape>
```

---

## id attribute :: textbox :: vml
`id-attribute--textbox--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

A name that provides a unique identifier for a textbox. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* id=" *expression* ">

**Script Syntax**

*element* .id="*expression*"

*expression*=*element*.id

**Remarks**

Use **ID** to refer to a specific textbox. Once you have created a textbox and given it an ID, you can use the ID name when you want to manipulate the textbox.

*VML Standard Attribute*

**Example**

The shape has a textbox ID called "mytextbox".

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:10pt;left:10pt;width:50pt;height:50pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:textbox id="mytextbox">
   VML
   </v:textbox/>
   </v:shape>
```

---

## id attribute :: vmlframe :: vml
`id-attribute--vmlframe--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a unique identifier for the frame. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* ID=" *expression* ">

**Script Syntax**

*element* .ID="*expression*"

*expression*=*element*.ID

**Remarks**

Use **ID** to reference a frame. For example, you can move the frame around on the page by changing the frame position referenced by the **ID**.

*VML Standard Attribute*

**Example**

The **ID** of the frame is "frame01".

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'
   </v:vmlframe>
```

---

## matrix attribute :: shadow :: vml
`matrix-attribute--shadow--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a perspective transform for a shadow. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* matrix=" *expression* ">

**Script Syntax**

*element* .matrix="*expression*"

*expression*=*element*.matrix

**Remarks**

A perspective transform matrix in the form "sxx,sxy,syx,syy,px,py" where s= scale and p = perspective. If offset is in absolute units then px, py are in 1/emu units; otherwise they are an inverse fraction of the shape size.

*VML Standard Attribute*

---

## matrix attribute :: skew :: vml
`matrix-attribute--skew--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a perspective transform of a skew. Read/write. **String**.

**Applies To**

**Tag Syntax**

<o: *element* matrix=" *expression* ">

**Script Syntax**

*element* .matrix="*expression*"

*expression*=*element*.matrix

**Remarks**

The matrix is a string in the form "sxx, sxy, syx, syy, px, py" where s is scale, p is perspective, and x and y are x and y values. If [Offset](offset-attribute--skew--vml.html) is in absolute units, then px and py are in emu^-1 [units](msdn-online-vml-units.html) (otherwise they are an inverse fraction of the shape size). The default value is "1,0,0,1,0,0".

*Microsoft Office Extensions Attribute*

---

## offset attribute :: shadow :: vml
`offset-attribute--shadow--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines how far the shadow extends past the shape. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* offset=" *expression* ">

**Script Syntax**

*element* .offset="*expression*"

*expression*=*element*.offset

**Remarks**

The default offset for the x value is 2pt and the default for the y value is 2pt. Values are either an absolute measurement, or a fractional value of shape. If fractional, they range from 50% to -50%.

*VML Standard Attribute*

**Example**

The shape has a shadow with an offset of 5 points down and 10 points to the right.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" offset="10pt,5pt"/>
   </v:shape>
```

---

## offset attribute :: skew :: vml
`offset-attribute--skew--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the offset of the skew. Read/write **VgVector2D**.

**Applies To**

**Tag Syntax**

<o: *element* offset=" *expression* ">

**Script Syntax**

*element* .offset="*expression*"

*expression*=*element*.offset

**Remarks**

Determines the amount of x and y offset from the shape's original location. Values are defined in absolute measurement or fractional values of a shape (ranging from -0.5 to +0.5). Default is 0,0.

*Microsoft Office Extensions Attribute*

---

## on attribute :: callout :: vml
`on-attribute--callout--vml.md`

					

					

Şeklin belirtme çizgisi olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* on=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir. Değer **True**olarak ayarlandıysa şekil bir açıklama balonudur.

Microsoft Office Uzantıları Özniteliği

---

## on attribute :: extrusion :: vml
`on-attribute--extrusion--vml.md`

					

					

Ekstrüzyon görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

Varsayılan değer False değeridir. Değer **True**olarak ayarlanmadığı sürece bir ekstrüzyon görüntülenmez.

Microsoft Office Uzantıları Özniteliği

---

## on attribute :: fill :: vml
`on-attribute--fill--vml.md`

					

					

Dolgunun görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

False dolgu görüntülenmez. Varsayılan değer True .

VML Standart Özniteliği

              **Örnek**

Dolgu kırmızı olarak tanımlanmış olsa da görüntülenmez.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill color="red" on="False"/>
   </v:shape>
```

---

## on attribute :: shadow :: vml
`on-attribute--shadow--vml.md`

					

					

Bir gölgenin görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

True gölge görüntülenir. Varsayılan değer False değeridir.

VML Standart Özniteliği

              **Örnek**

Gölge görüntülenir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True"/>
   </v:shape>
```

---

## on attribute :: skew :: vml
`on-attribute--skew--vml.md`

					

					

Eğme görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

Varsayılan değer False değeridir. Değer **True**olarak ayarlanmadığı sürece bir eğme görüntülenmez.

Microsoft Office Uzantıları Özniteliği

---

## on attribute :: stroke :: vml
`on-attribute--stroke--vml.md`

					

					

Vuruşun görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

False vuruş görüntülenmez. Varsayılan değer True .

VML Standart Özniteliği

              **Örnek**

Vuruş görüntülenmez.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="blue"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke on="False"/>
   </v:shape>
```

---

## on attribute :: textpath :: vml
`on-attribute--textpath--vml.md`

					

					

Metnin görüntülenip görüntülenmeyeceğini tanımlar. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* on=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .on="*ifadesi*"

              *ifade*=*öğesi*.on

              **Açıklamalar**

Varsayılan değer False . Metin yolunda metin görüntülemek için bu değerin True olarak ayarlanması gerekir.

VML Standart Özniteliği

              **Örnek**

Metin yolundaki metin görüntülenir.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## opacity attribute :: fill :: vml
`opacity-attribute--fill--vml.md`

					

					

Dolgunun saydamlığını tanımlar. Okuma/yazma. VgFraction [.](msdn-online-vml-vgfraction-data-type.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* opacity=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .opacity="*ifadesi*"

.opacity* ifade=*öğesi

              **Açıklamalar**

Varsayılan değer 1,0'dır.

VML Standart Özniteliği

              **Örnek**

Şeklin dolgusu 50% saydam olacaktır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill opacity="50%" color="red"/>
   </v:shape>
```

---

## opacity attribute :: shadow :: vml
`opacity-attribute--shadow--vml.md`

					

					

Gölgenin saydamlığını belirler. Okuma/yazma. 
              [VgFraction](msdn-online-vml-vgfraction-data-type.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* opacity=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .opacity="*ifadesi*"

.opacity* ifade=*öğesi

              **Açıklamalar**

Varsayılan değer 1'dir. 0 değeri tamamen saydam bir gölge oluşturur.

VML Standart Özniteliği

              **Örnek**

Şeklin 50% saydam bir gölgesi vardır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor= "red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m  1,1 l 1,200,200,200, 200,1 x e">
   <v:shadow on="True" opacity="50%"/>
   </v:shape>
```

---

## opacity attribute :: stroke :: vml
`opacity-attribute--stroke--vml.md`

					

					

Bir vuruşun saydamlık miktarını tanımlar. Okuma/yazma. VgFraction .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* opacity=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .opacity="*ifadesi*"

.opacity* ifade=*öğesi

              **Açıklamalar**

Varsayılan değer 1,0'dır.

VML Standart Özniteliği

              **Örnek**

Vuruş 50% saydamdır.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke opacity="50%"/>
   </v:shape>
```

---

## origin attribute :: fill :: vml
`origin-attribute--fill--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the center of a fill image. Read/write. [VgVector2D](msdn-online-vml-ivgvector2d-data-type.html) .

**Applies To**

**Tag Syntax**

<v: *element* origin=" *expression* ">

**Script Syntax**

*element* .origin="*expression*"

*expression*=*element*.origin

**Remarks**

Specifies a point relative to the upper left corner of the image; this point is treated as the origin of the image. Default is the center of the image. The vector is a fraction of the width and height of the image.

*VML Standard Attribute*

**Example**

The image of the fill is shifted left to a point 50% of the width of the shape .

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="pattern" origin="0.5,0" src="myimage.gif"/>
   </v:shape>
```

---

## origin attribute :: shadow :: vml
`origin-attribute--shadow--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the center of the shadow. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* origin=" *expression* ">

**Script Syntax**

*element* .origin="*expression*"

*expression*=*element*.origin

**Remarks**

A pair of fractional values of the shape, ranging from 50% to -50%. The default value is 0,0.

*VML Standard Attribute*

**Example**

The shadow has an origin that is 20% down and 20% to the right of the shape's origin.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" origin="20%,20%"/>
   </v:shape>
```

---

## origin attribute :: skew :: vml
`origin-attribute--skew--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the origin of the skew. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<o: *element* origin=" *expression* ">

**Script Syntax**

*element* .origin="*expression***"**

*expression*=*element*.origin

**Remarks**

Values are typically a percentage of the shape's size and range from -0.5 to +0.5. Larger values are allowed that give offsets as multiples of the shape's size. The default is 0,0.

*Microsoft Office Extensions Attribute*

---

## origin attribute :: vmlframe :: vml
`origin-attribute--vmlframe--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the origin of the clipping region of the frame. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* origin=" *expression* ">

**Script Syntax**

*element* .origin="*expression*"

*expression*=*element*.origin

**Remarks**

The default value is 0,0. Note that **Origin** only works if [Clip](msdn-online-vml-clip-attribute.html) is **True**. In this attribute, the origin is defined as the upper left corner of the frame.

*VML Standard Attribute*

**Example**

The origin of the clipping region is 100pt,100pt.

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'
   </v:vmlframe>
```

---

## position attribute :: fill :: vml
`position-attribute--fill--vml.md`

					

					

Dolgu görüntüsünün konumunu tanımlar. Okuma/yazma. VgVector2D [.](msdn-online-vml-ivgvector2d-data-type.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* position=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .position="*ifadesi*"

              *ifade*=*öğesi*.position

              **Açıklamalar**

Şekilde resmin kaynağını konumlandırmak için bir nokta belirtir. Varsayılan, kapsayıcı dikdörtgeninin merkezidir. Vektör, görüntünün genişliğinin ve yüksekliğinin bir bölümüdür.

VML Standart Özniteliği

              **Örnek**

Dolgu resmi, şeklin genişliğinin 50% bir noktaya kaydırılır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="pattern" position="0.5,0" src="myimage.gif"/>
   </v:shape>
```

---

## position attribute :: h :: vml
`position-attribute--h--vml.md`

					

					

Tanıtıcının thex ve y değerlerini belirtir. VgVector2D okuma/yazma.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* position=" *ifadesi* ">

              **Açıklamalar**

x ve y değerleri aşağıdaki türlerden biri olabilir:

- sabit
- formül (örneğin, @2)
- ayarla (örneğin, #3)
- orta
- topleft
- alttan

              *ayarlama* dışında yukarıdaki türlerden herhangi biri belirtilirse, tutamaç konumu bu boyutta sabitlenir. Ayarlama tutamacı belirtilirse, tutamacı bu boyutta hareket etmek serbesttir ve ayarlama değeri tutamacın konumuna göre belirlenir.

              [Polar](msdn-online-vml-polar-attribute.html) özniteliği belirtilirse, **Position** özniteliği x ve y yerine tanıtıcının yarıçap ve açı değerlerini temsil eder.

Varsayılan değer 0,0'dır.

VML Standart Özniteliği

---

## position attribute :: lock :: vml
`position-attribute--lock--vml.md`

					

					

Bir şeklin konumunun düzenleyicide kilitlenip kilitlenmediğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* position=" *ifadesi* ">

              **Açıklamalar**

True şeklin konumu düzenleyicide kilitlenir. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## position attribute :: shape :: vml
`position-attribute--shape--vml.md`

					

					

Bir öğeyi yerleştirmek için kullanılan konumlandırma türünü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="position: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style.position="*ifadesi*"

.style.position* ifadesi=*öğesi

              **Açıklamalar**

              **Position** özniteliği, stil sayfalarıyla kullanılan standart HTML **Position** özniteliğine benzer.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| duruk | Temerrüt. öğesi, sayfanın normal akışına göre konumlandırılır. ÜstveSolöznitelikleri yoksayılır. Nesne satır içinde sabitlenmişse ve bu yalnızca Microsoft Word'de gerçekleşirse, bu değer kullanılır. | 
| mutlak | öğesi üst öğeye göre konumlandırılır ve Üstve Solözniteliklerini. Bu değer, Microsoft Word ve Microsoft Excel kayan nesneleri ve Microsoft PowerPoint slaytları tarafından kullanılır. | 
| akraba | öğesi sayfanın normal akışına göre konumlandırılır, ancak ÜstveSolöznitelikleri kullanılır. Çakışan öğelerin çakışmasıZ-Indexözniteliği tarafından yönetilir. | 

VML Standart Özniteliği

              **Örnek**

Dikdörtgenin konumu, *göreli* stili kullanılarak görüntülenir.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
              [Konum Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264090(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## rotation attribute :: lock :: vml
`rotation-attribute--lock--vml.md`

					

					

Düzenleyicide şekillerin döndürülebilmesine izin verilip verilmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* rotation=" *ifadesi* ">

              **Açıklamalar**

True , düzenleyicide şekillerin döndürülmesine izin verilmez. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## rotation attribute :: shape :: vml
`rotation-attribute--shape--vml.md`

					

					

Şeklin döndürülmüş olduğu açıyı tanımlar. Okuma/yazma. 
              [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="rotation: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .rotation="*ifadesi*"

.rotation* ifadesi=*öğesi

              **Açıklamalar**

Derece cinsinden değer pozitif veya negatif olabilir ve 360'tan büyük değerler 360 derecelik bir daireye modülerleştirilir. Pozitif açılar saat yönündedir. Varsayılan değer 0'dır.

Şeklin, döndürme sonrasında yeni sınırlayıcı kutu koordinatlarını yansıtacak şekilde yeniden konumlandırıldığını unutmayın.

Ayrıca, betik oluşturmak için **stili** özniteliğinin kullanılmadığını ve **Döndürme** şeklin doğrudan özniteliği olarak işlendiğini unutmayın.

              **Döndürme** özniteliği, stiller için standart HTML **Döndürme** özniteliğine benzer.

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Dikdörtgen 45 derece eğilir.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;rotation:45">
   </v:rect>
```
              [Döndürme Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264091(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## size attribute :: fill :: vml
`size-attribute--fill--vml.md`

					

					

Dolgu için görüntünün boyutunu tanımlar. Okuma/yazma. VgVector2D [.](msdn-online-vml-ivgvector2d-data-type.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* size=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .size="*ifadesi***"**

              *ifade*=*öğesi*.size

              **Açıklamalar**

Varsayılan değer, özgün görüntünün boyutudur. Şekilden büyük olan boyutlar görüntünün büyütülmüş ancak kırpılmış bir sürümünü görüntüler.

VML Standart Özniteliği

              **Örnek**

Görüntünün özgün boyutu 50'ye 50 nokta olsa da, resim dolgunun ortasında 10'a 10 görüntü olarak görüntülenir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill src="myimage.gif" type="frame" size="10pt,10pt"/>
   </v:shape>
```

---

## size attribute :: vmlframe
`size-attribute--vmlframe.md`

					

					

Çerçevenin kırpma bölgesinin boyutunu tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* size=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .size="*ifadesi*"

              *ifade*=*öğesi*.size

              **Açıklamalar**

Varsayılan değer 0,0'dır. 
              **Boyutu** yalnızca [Clip](msdn-online-vml-clip-attribute.html)**True**ise çalıştığını unutmayın. Bu öznitelikte boyut, çerçevenin genişliği ve yüksekliği olarak tanımlanır.

VML Standart Özniteliği

              **Örnek**

Kırpma bölgesinin boyutu 50pt, 50pt olacaktır.

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'>
   </v:vmlframe>
```

---

## src attribute :: fill :: vml
`src-attribute--fill--vml.md`

					

					

Dolgu için yüklenecek görüntüyü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* src=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .src="*ifadesi***"**

.src* ifadesi=*öğesi

              **Açıklamalar**

Görüntü ve desen dolguları için yüklenecek görüntünün URL'si. Bir resmin görünmesi için bu öznitelik her zaman mevcut olmalı ve geçerli görüntü verilerine işaret etmelidir. Bu öznitelik tek başına görünürse (**HRef** veya **Title** özniteliği) görüntü bağlanır.

VML Standart Özniteliği

              **Örnek**

Kaynak olarak myimage.gif dosyasını kullanan kutucuklu görüntü görüntülenir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="tile" src="myimage.gif"/>
   </v:shape>
```

---

## src attribute :: imagedata :: vml
`src-attribute--imagedata--vml.md`

					

					

Görüntü için bir kaynak tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* src=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .src="*ifadesi*"

.src* ifadesi=*öğesi

              **Açıklamalar**

Bu öznitelik her zaman [ImageData](msdn-online-vml-imagedata-element.html) öğesiyle kullanılmalıdır ve bir resmin görüntülenmesi için geçerli görüntü verilerine işaret etmelidir. Bu öznitelik [HRef](https://www.bing.com/search?q=HRef) veya [Title](title-attribute--imagedata--vml.html)olmadan görünürse, görüntü bağlanır.

VML Standart Özniteliği

              **Örnek**

Görüntünün kaynağı "kids.jpg" adlı bir dosyadır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata src="kids.jpg"/>
   </v:shape>
```

---

## src attribute :: stroke :: vml
`src-attribute--stroke--vml.md`

					

					

Kontur dolgusu için yüklenecek kaynak görüntüyü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* src=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .src="*ifadesi*"

.src* ifadesi=*öğesi

              **Açıklamalar**

Görüntü ve desen dolguları için yüklenecek görüntünün URL'si. Bir resmin görünmesi için bu öznitelik her zaman mevcut olmalı ve geçerli görüntü verilerine işaret etmelidir. Bu öznitelik tek başına görünüyorsa, yani **HRef** veya **Title**yoksa, resim bağlanır.

VML Standart Özniteliği

              **Örnek**

Vuruş, cylinder.gif dosyası tarafından belirtilen görüntüyle oluşturulur.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke src="cylinder.gif" filltype="tile" width="10pt"/>
   </v:shape>
```

---

## src attribute :: vmlframe :: vml
`src-attribute--vmlframe--vml.md`

					

					

Çerçeve için veri kaynağını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* src=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .src="*ifadesi*"

.src* ifadesi=*öğesi

              **Açıklamalar**

              **Src** özniteliği aşağıdaki söz dizimlerini içerebilir:

- Dış dosyanın URL'si. Dosya aşağıdaki biçime sahip bir XML dosyası olmalıdır: - `<xml xmlns:v = "urn:schemas-microsoft-com:vml"> . . . </xml>`
- Dosyanın içinde, bu söz dizimi kullanılarak başvurulabilecek geçerli kimliklere sahip bir veya daha fazla VML şekline sahip olmanız gerekir: - `filename#shapename`
- Aşağıdaki başvuruda, dış dosyalar .vml uzantısına sahiptir, ancak herhangi bir uzantı kullanılabilir: - `external.vml#image01`
- Aşağıdaki söz dizimini kullanarak aynı dosya içindeki bir şekle başvurabilirsiniz: - `#shapename`

              **Clip** false ise, şekil çerçeveye sığacak şekilde ölçeklendirilir. True , şeklin çerçeve dışındaki bölümleri görüntülenmez.

              [Kaynak](origin-attribute--vmlframe--vml.html) ve [Boyutu](size-attribute--vmlframe.html)**Clip** True kullanılmayacağını unutmayın.

VML Standart Özniteliği

              **Örnek**

Dış dosyada tanımlanan görüntü kırpılır.

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'>
   </v:vmlframe>
```

---

## title attribute :: fill :: vml
`title-attribute--fill--vml.md`

					

					

Dolgu görüntüsünün başlığını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:title=" *ifadesi* ">

              **Açıklamalar**

Bu özniteliğin bir değeri varsa, vuruş görüntüsü eklenir. Özniteliğin gerçek değeri, fare işaretçisi resmin üzerinden geçtiğinde resimle birlikte görüntülenecek metindir.

Microsoft Office Uzantıları Özniteliği

---

## title attribute :: imagedata :: vml
`title-attribute--imagedata--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the title of a fill image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* o:title=" *expression* ">

**Script Syntax**

*element* .title="*expression*"

*expression*=*element*.title

**Remarks**

If this attribute has a value, then the image is embedded. The actual value of the attribute is the text to be displayed with the picture when the mouse pointer passes over the image.

**Microsoft Office Extensions Attribute**

---

## title attribute :: shape :: vml
`title-attribute--shape--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the text displayed when the mouse pointer moves over the shape. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* title=" *expression* ">

**Script Syntax**

*element* .title="*expression*"

*expression*=*element*.title

**Remarks**

The **Title** attribute is similar to the standard HTML **Title** attribute. The behavior of a title is similar to a Microsoft Windows ToolTip.

**VML Standard Attribute**

**Example**

The title of the shape is "ToolTip display" and will appear when the mouse pointer moves over the shape.

```
   <v:rect id=myrect fillcolor="red" title="ToolTip display"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
[Title Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264097(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## title attribute :: stroke :: vml
`title-attribute--stroke--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the title of a stroke image. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* title=" *expression* ">

**Script Syntax**

*element* .title="*expression*"

*expression*=*element*.title

**Remarks**

If this attribute has a value, then the stroke image is *embedded*. The actual value of the attribute is the text to be displayed with the picture when the mouse pointer moves over the image.

If the **HRef** tag is used, then **Title** is ignored.

This attribute is used by Microsoft Office but is not used by Microsoft Internet Explorer.

**Microsoft Office Extensions Attribute**

---

## to attribute :: curve :: vml
`to-attribute--curve--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the ending point of a curve. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* to=" *expression* ">

**Script Syntax**

*element* .to="*expression*"

*expression*=*element*.to

**Remarks**

Defines the ending point of a cubic bezier curve in the coordinate space of the parent element. If the parent is not a VML element, the default [unit](msdn-online-vml-units.html) is a pixel (but in, cm, mm, pt, pc may also be specified). Default is 30,20.

**VML Standard Attribute**

**Example**

The curve is smiling. It starts at the left and ends at the right. The two control points are situated along the way so as to pull the curve down to give the appearance of a smile.

```
   <v:curve id="mycurve"
   from="10pt,10pt" to="100pt,10pt"
   control1="40pt,30pt" control2="70pt,30pt">
   </v:curve>
```

---

## to attribute :: line :: vml
`to-attribute--line--vml.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the ending point of a line. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* to=" *expression* ">

**Script Syntax**

*element* .to="*expression*"

*expression*=*element*.to

**Remarks**

Defines the ending point of the line in the coordinate space of the parent element.If the parent is not a VML element, the default [unit](msdn-online-vml-units.html) is a pixel (but in, cm, mm, pt, pc may also be specified). Default is 10,10.

**VML Standard Attribute**

**Example**

The line ends at a location 100 points down and 100 points to the right of the top left corner of the parent space.

```
   <v:line id="myline"
   from="10pt,10pt" to="100pt,100pt">
   </v:line>
```

---

## type attribute :: callout :: vml
`type-attribute--callout--vml.md`

					

					

Açıklama balonu türünü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* type=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- dikdörtgen (varsayılan)
- roundedrectangle
- Oval
- bulut

Microsoft Office Uzantıları Özniteliği

---

## type attribute :: extrusion :: vml
`type-attribute--extrusion--vml.md`

					

					

Şeklin ekstrüzyon şeklini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* type=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .type="*ifadesi*"

              *ifade*=*öğesi*.type

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| koşut | Ekstrüzyon, projeksiyon merkezinin sonsuz uzak olması için işlenir; yani, ekstrüzyon çizgileri yakınsanmıyor (perspektif projeksiyonlarından farklı olarak). Temerrüt. | 
| Perspektif | Ekstrüzyon, izdüşüm merkezine işlenir ve bu, izdüşümsüz nesnelerin kaybolma noktasıyla aynıdır. | 

Microsoft Office Uzantıları Özniteliği

---

## type attribute :: fill :: vml
`type-attribute--fill--vml.md`

					

					

Dolgu türünü belirler. Okuma/yazma. VgFillType .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* type=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .type="*ifadesi*"

              *ifade*=*öğesi*.type

              **Açıklamalar**

Değerler şunlardır:

| Tür | Açıklama | 
|---|---|
| katı | Dolgu deseni düzdür. Temerrüt. | 
| gradyan | Dolgu renkleri, doğrusal gradyan içinde alttan üste doğru bir araya geliyor. | 
| gradyansal | Dolgu renkleri radyal gradyan içinde bir araya geliyor. | 
| kiremit | Dolgu resmi kutucukludur. | 
| desen | Resim, dolgu renklerini kullanarak bir desen oluşturmak için kullanılır. | 
| çerçeve | Resim şekli doldurmak için esnetilir. | 

VML Standart Özniteliği

              **Örnek**

myimage.gifgörüntü deseni kullanılarak kırmızı ön plan ve mavi arka plan dolgusu oluşturulur.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill color="red" color2="blue" type="pattern" src="myimage.gif"/>
   </v:shape>
```

---

## type attribute :: shadow :: vml
`type-attribute--shadow--vml.md`

					

					

Gölge türünü belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* type=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .type="*ifadesi*"

              *ifade*=*öğesi*.type

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| tek | Tek gölge. Temerrüt. | 
| çift | Çift gölge. [Color2](color2-attribute--shadow--vml.html)ikinci gölgenin rengi için kullanılır ve ikinci gölgenin uzaklığı için[Offset2](msdn-online-vml-offset2-attribute.html)kullanılır. | 
| Perspektif | Perspektif gölgesi. | 
| shapeRelative | Gölge şekle göre oluşturulur. | 
| drawingRelative | Gölge, çizime göre oluşturulur. | 
| Kabartma | Gölgenin kabarmış bir görünümü var. | 

VML Standart Özniteliği

              **Örnek**

İkinci gölge yeşili ve 5 nokta aşağı ve sağa uzaklığı olan bir çift gölge oluşturulur.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" type="double" color2="green" offset2="5pt,5pt"/>
   </v:shape>
```

---

## type attribute :: shape :: vml
`type-attribute--shape--vml.md`

					

					

              [ShapeType](msdn-online-vml-shapetype-element.html) öğesinin kimliğine bir başvuru tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

```
<v:
          element 
          type=" expression ">
```
              **Betik Sözdizimi**

```
element 
          .type="#expression"
```
```
expression=element .type
```
              **Açıklamalar**

              **Type** özniteliği bir **ShapeType** öğesinin kimliğine başvuruyorsa, şekil oluşturmak için şablon olarak **ShapeType** dolguları, yolları ve vuruşları kullanılır. 
              **ShapeType** türetilen değerler, tek tek şekil değerleri tarafından geçersiz kılınabilir.

Etiketlerde kullanılırsa, dize değeri bir sayı işareti (#) simgesiyle başlamalıdır.

VML Standart Özniteliği

              **Örnek**

              **ShapeType** şekli, kimlik olarak "mytype" ile oluşturulur.

```
   <v:shapetype id="mytype"
   fillcolor="red" strokecolor="blue"
   coordorigin="0 0" coordsize="200 200">
   <v:path v="m 0,0 l 0,200, 200,200, 200,0 x e"/>
   </v:shapetype>
```
Daha sonra **ShapeType** değerlerini kullanarak bir şekil oluşturursanız, şekil shapeType "mytype" özniteliklerine sahip olur; başka bir ifadeyle , "shape01" mavi vuruşlu kırmızı dolguya sahip olur.

```
   <v:shape id="shape01" type="#mytype"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:shape>
```
Devralınan değerleri, örneğin rengi yeşil olarak değiştirerek geçersiz kılabilirsiniz.

```
   <v:shape id="shape02" type="#mytype"
   fillcolor="green"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:shape>
```
              [Tür Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264099(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml accentbar attribute
`msdn-online-vml-accentbar-attribute.md`

					

					

Açıklama balonuyla bir vurgu çubuğunun kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* accentbar=" *ifadesi* ">

              **Açıklamalar**

True belirtme çizgisi bir vurgu çubuğu kullanır. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml adjusthandles attribute
`msdn-online-vml-adjusthandles-attribute.md`

					

					

Şeklin tutamaçlarının düzenlenip düzenlenemeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* adjusthandles=" *ifadesi* ">

              **Açıklamalar**

True bir şeklin ayarlama tutamaçları grafik düzenleyici tarafından değiştirilemez. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml alignshape attribute
`msdn-online-vml-alignshape-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether an image will align with a shape. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* alignshape=" *expression* ">

**Script Syntax**

*element* .alignshape="*expression*"

*expression*=*element*.alignshape

**Remarks**

If **True**, the image used to create the fill is aligned with the shape. If **False**, the image used to create the fill is aligned with the window. Default is **True**.

*VML Standard Attribute*

**Example**

The tiled fill image created from myimage.gif is aligned with the window, not the shape; even though the shape is rotated, the image is not.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50;rotation:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill alignshape="False" type="tile" src="myimage.gif"/>
   </v:shape>
```

---

## msdn online vml allowoverlap attribute
`msdn-online-vml-allowoverlap-attribute.md`

					

					

Bir şeklin diğer şekillerle çakışabileceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:allowoverlap=" *ifadesi* ">

              **Açıklamalar**

False ise, Standart HTML **Float** stil özniteliğinin sol ve sağ değerlerinin benzetimini yapmak için Microsoft Word tarafından kullanılır. Varsayılan değer True değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml alt attribute
`msdn-online-vml-alt-attribute.md`

					

					

Grafik yerine görüntülenecek alternatif metni tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* alt=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .alt="*ifadesi*"

.alt* ifade=*öğesi

              **Açıklamalar**

              **Alt** özniteliği, standart HTML **Alt** özniteliğine benzer. Bu öznitelik, sayfadaki grafik öğeleri açıklamak için metni konuşmaya dönüştüren tarayıcılar için bir yol sağlar.

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Aşağıdaki **Alt** öğesi, Web sayfalarını konuşulan tümceciklere dönüştüren tarayıcılarda "Kırmızı dikdörtgen" tümceciği görüntüler.

```
   <v:rect id=myrect fillcolor="red" alt="Red rectangle"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
              [Alt Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229663(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml arcsize attribute
`msdn-online-vml-arcsize-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of roundness for a rounded rectangle. Read/write. [VgFraction](msdn-online-vml-vgfraction-data-type.html) .

**Applies To**

**Tag Syntax**

<v: *element* arcsize=" *expression* ">

**Script Syntax**

*element* .arcSize="*expression*"

*expression*=*element*.arcSize

**Remarks**

Defines the rounded corners of a rounded rectangle as a percentage of half the smaller dimension of the length and width of a rectangle. 0% would have square corners, and 100% would form circular corners. A square with an **ArcSize** value of 1.0 would be a circle. The default value is 0.2 (20%).

*VML Standard Attribute*

**Example**

The rounded rectangle is drawn with tight-but-rounded corners.

```
   <v:roundrect id=myrr
   style="height:100;left:100;top:100;width:200"
   fillcolor="red"
   arcsize="5%">
   </v:roundrect>
```

---

## msdn online vml arrowok attribute
`msdn-online-vml-arrowok-attribute.md`

					

					

Ok uçlarının görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* arrowok=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .arrowok="*ifadesi*"

.arrowok* ifadesi=*öğesi

              **Açıklamalar**

False , yolun ok başlıkları olmaz. Varsayılan değer False ' dir. Bu öznitelik, üst veya **Stroke** öğesindeki diğer tüm ok ucu özniteliklerini geçersiz kılar.

VML Standart Özniteliği

              **Örnek**

Yolun ok ucu olmaz.

```
   <v:line id="whatsmyline"
   style="position:relative"
   from="114pt,66pt" to="402pt,66pt"
   strokecolor="black">
   <v:stroke startarrow="block" endarrow="block"/>
   <v:path arrowok="False"/>
   </v:line>
```

---

## msdn online vml aspect attribute
`msdn-online-vml-aspect-attribute.md`

					

					

Dolgu görüntüsü en boy oranının nasıl korunacağını belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* aspect=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .aspect="*ifadesi*"

              *ifade*=*öğesi*.aspect

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| yok saymak | En önemli sorunları yoksayın. Temerrüt. | 
| en azından | Görüntü en az Boyutkadar büyüktür. | 
| en az | Görüntü Boyut'den büyük değil. | 

VML Standart Özniteliği

              **Örnek**

Dolguyu oluşturan resim 10 punta 10 punta büyük veya bu boyuta eşit.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill aspect="atleast" size="10pt,10pt" src="myimage.gif"/>
   </v:shape>
```

---

## msdn online vml aspectratio attribute
`msdn-online-vml-aspectratio-attribute.md`

					

					

Bir şeklin en boy oranının düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* aspectratio=" *ifadesi* ">

              **Açıklamalar**

True bir şeklin en boy oranı düzenleyici tarafından değiştirilemez. Bu, şekillerin yalnızca izotropik olarak yeniden boyutlandırılabilmesi için köşe yeniden boyutlandırma tutamaçlarını kilitleme etkisine sahiptir. Varsayılan değer False ' dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml autorotationcenter attribute
`msdn-online-vml-autorotationcenter-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the center of rotation will be the geometric center of the extrusion. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<o: *element* autorotationcenter=" *expression* ">

**Script Syntax**

*element* .autorotationcenter="*expression*"

*expression*=*element*.autorotationcenter

**Remarks**

The geometric center of an extruded shape is 0,0,0. If the value of this attribute is **False**, the center of rotation is determined by the [RotationCenter](msdn-online-vml-rotationcenter-attribute.html) attribute. The default is **False**.

*Microsoft Office Extensions Attribute*

---

## msdn online vml backdepth attribute
`msdn-online-vml-backdepth-attribute.md`

					

					

Geriye doğru ekstrüzyon miktarını tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* backdepth=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .backdepth="*ifadesi*"

.backdepth* ifade=*öğesi

              **Açıklamalar**

Geriye doğru ekstrüzyon, şeklin arkasında gibi görünen ekstrüzyon miktarıdır. Varsayılan birimler nokta cinsindendir ve varsayılan değer 36pt'dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml bilevel attribute
`msdn-online-vml-bilevel-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether an image will be displayed in black and white. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* bilevel=" *expression* ">

**Script Syntax**

*element* .bilevel="*expression*"

*expression*=*element*.bilevel

**Remarks**

If **True**, the image will be displayed using two colors (black and white). The default is **False**. This creates an effect similar to posterization.

*VML Standard Attribute*

**Example**

The image will be displayed in black and white only.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata bilevel="True" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml blacklevel attribute
`msdn-online-vml-blacklevel-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the intensity of black in an image. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<v: *element* blacklevel=" *expression* ">

**Script Syntax**

*element* .blacklevel="*expression*"

*expression*=*element*.blacklevel

**Remarks**

Allows the color level to be modified so that blacks appear as true blacks, and all other colors are visible as shades above black. The default value is 0. While any number between positive and negative infinity is permitted, values less than -0.5 will display as all black and values greater than 0.5 will display as all white.

*VML Standard Attribute*

**Example**

The image will be displayed with very dark tones.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata blacklevel="-0.2" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml borderbottomcolor attribute
`msdn-online-vml-borderbottomcolor-attribute.md`

					

					

Satır içi şeklin alt kenarlık rengi. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:borderbottomcolor=" *ifadesi* ">

              **Açıklamalar**

Microsoft Word tarafından kullanılır.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Sıfır | Kenarlık rengi yok. Temerrüt. | 
| Renk | Kenarlık için kullanılan renk. | 
| Bu | Uygulamanın kullanıcı arabiriminde otomatik seçildiğini gösterir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml borderleftcolor attribute
`msdn-online-vml-borderleftcolor-attribute.md`

					

					

Satır içi şeklin sol kenarlık rengi. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* borderleftcolor=" *ifadesi* ">

              **Açıklamalar**

Microsoft Word tarafından kullanılır.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Sıfır | Kenarlık rengi yok. Temerrüt. | 
| Renk | Kenarlık için kullanılan renk. | 
| Bu | Uygulamanın kullanıcı arabiriminde otomatik seçildiğini gösterir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml borderrightcolor attribute
`msdn-online-vml-borderrightcolor-attribute.md`

					

					

Satır içi şeklin sağ kenarlık rengi. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* borderrightcolor=" *ifadesi* ">

              **Açıklamalar**

Microsoft Word tarafından kullanılır.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Sıfır | Kenarlık rengi yok. Temerrüt. | 
| Renk | Kenarlık için kullanılan renk. | 
| Bu | Uygulamanın kullanıcı arabiriminde otomatik seçildiğini gösterir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml bordertopcolor attribute
`msdn-online-vml-bordertopcolor-attribute.md`

					

					

Satır içi şeklin üst kenarlık rengi. Okuma/yazma. VgColor .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:bordertopcolor=" *ifadesi* ">

              **Açıklamalar**

Microsoft Word tarafından kullanılır.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Sıfır | Kenarlık rengi yok. Temerrüt. | 
| Renk | Kenarlık için kullanılan renk. | 
| Bu | Uygulamanın kullanıcı arabiriminde otomatik seçildiğini gösterir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml brightness attribute
`msdn-online-vml-brightness-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the overall brightness of a scene. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<o: *element* brightness=" *expression* ">

**Script Syntax**

*element* .brightness="*expression*"

*expression*=*element*.brightness

**Remarks**

The default value is 20,000.

*Microsoft Office Extensions Attribute*

---

## msdn online vml bullet attribute
`msdn-online-vml-bullet-attribute.md`

					

					

Şeklin grafik madde işareti olup olmadığını belirler. VgTriState okuma/yazma.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:bullet=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False ' dir. True şekil grafik madde işaretidir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil bir madde işareti.

```
   <v:rect id=myrect fillcolor="red" o:bullet="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml button attribute
`msdn-online-vml-button-attribute.md`

					

					

Şeklin düğme olarak işlenip işlenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:button=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False ' dir. True şekil bir düğme olarak işlenir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil bir düğmedir.

```
   <v:rect id=myrect fillcolor="red" o:button="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml bwmode attribute
`msdn-online-vml-bwmode-attribute.md`

					

					

Bir şeklin siyah beyaz çıkış cihazları için nasıl işleneceğini belirler. Okuma/yazma. 
              [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:bwmode=" *ifadesi* ">

              **Açıklamalar**

Bir şekil siyah beyaz bir yazıcıya yazdırıldığında veya bir uygulamada siyah beyaz görünümde görüntülendiğinde, çeşitli seçenekler mümkündür. Bu özniteliğin değerleri hakkında daha fazla bilgi için VgBlackWhiteMode [ konusuna bakın. Varsayılan değer otomatik değeridir.](msdn-online-vml-vgblackwhitemode.html)

              **otomatik** belirtilirse, normal siyah beyaz çıkışın davranışını belirlemek için [BWNormal](msdn-online-vml-bwnormal-attribute.html) ve saf siyah beyaz çıkışın davranışını belirlemek için [BWPure](msdn-online-vml-bwpure-attribute.html) kullanılır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin siyah beyaz modu otomatik .

```
   <v:rect id="myrect" fillcolor="red" o:bwmode="auto"
     style="top:1;left:1;width:20;height:20"/>
```

---

## msdn online vml bwnormal attribute
`msdn-online-vml-bwnormal-attribute.md`

					

					

Normal siyah beyaz çıkış cihazları için siyah beyaz modunu tanımlar. Okuma/yazma. 
              [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:bwnormal=" *ifadesi* ">

              **Açıklamalar**

              [BWMode](msdn-online-vml-bwmode-attribute.html) otomatik olarak ayarlandığında, bu öznitelik şeklin normal siyah beyaz olarak nasıl işleneceğini belirlemek için kullanılır.

Bu özniteliğin değerleri hakkında daha fazla bilgi için VgBlackWhiteMode [ konusuna bakın. Varsayılan değer otomatik değeridir.](msdn-online-vml-vgblackwhitemode.html)

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil, normal siyah beyaz çıkış için gri tonlamalı görüntü olarak işlenir.

```
   <v:rect id=myrect fillcolor="red" o:bwnormal="grayscale" o:bwmode="auto"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml bwpure attribute
`msdn-online-vml-bwpure-attribute.md`

					

					

Saf siyah beyaz çıkış cihazları için siyah beyaz modunu tanımlar. Okuma/yazma. 
              [VgBlackWhiteMode](msdn-online-vml-vgblackwhitemode.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:bwpure=" *ifadesi* ">

              **Açıklamalar**

              [BWMode](msdn-online-vml-bwmode-attribute.html) otomatik olarak ayarlandığında, şeklin saf siyah beyaz olarak nasıl işleneceğini belirlemek için bu öznitelik kullanılır.

Bu özniteliğin değerleri hakkında daha fazla bilgi için VgBlackWhiteMode [ konusuna bakın. Varsayılan olarak otomatik .](msdn-online-vml-vgblackwhitemode.html)

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil, saf siyah beyaz çıkış için yüksek karşıtlıklı bir görüntü olarak işlenir.

```
   <v:rect id=myrect fillcolor="red" o:bwpure="highcontrast" o:bwmode="auto"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml chromakey attribute
`msdn-online-vml-chromakey-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the color value of the image that will be treated as transparent. Read/write. **VgColor**.

**Applies To**

**Tag Syntax**

<v: *element* chromakey=" *expression* ">

**Script Syntax**

*element* .chromakey="*expression*"

*expression*=*element*.chromakey

**Remarks**

Use this attribute to make parts of an image transparent by keying the transparency to a specific color. For example, if you make the **Chromakey** value **black**, then any portion of the image that is black will be transparent, and the fill color will "show through" that portion of the image.

*VML Standard Attribute*

**Example**

The areas of the image that are solid black will become transparent, allowing the green fill color to show through those areas instead.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="green"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata chromakey="black" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml class attribute
`msdn-online-vml-class-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Refers to a definition of a CSS style. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* class=" *expression* ">

**Script Syntax**

*element* .classname="*expression*"

*expression*=*element*.classname

**Remarks**

The **class** attribute is similar to the standard HTML **class** attribute used with CSS style sheets.

Note that **classname** is used instead of **class** for scripting. Also note that for scripting, the **classname** can only be read; changing the value of **classname** will not change the rendering of the shape.

*VML Standard Attribute*

**See Also**

**Example**

A class for **width** is created with the style

```
   .narrowstyle {width:50;height:100}
```
Then the width is referenced by including the style. Note that the width andheight is not defined in the **style** attribute, but will be defined by the style.

```
   <v:shape id="rect01" class="narrowstyle"
   fillcolor="red" strokecolor="red"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
Note that **Class** only applies to CSS-type attributes.

---

## msdn online vml clip attribute
`msdn-online-vml-clip-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the clipping is on. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* clip=" *expression* ">

**Script Syntax**

*element* .clip="*expression*"

*expression*=*element*.clip

**Remarks**

If **Clip** is **False**, the shape will scale to fit the frame. If **True**, any parts of the shape that are outside the frame will not be displayed.

Note that [Origin](origin-attribute--vmlframe--vml.html) and [Size](size-attribute--vmlframe.html) won't be used unless **Clip** is **True**.

*VML Standard Attribute*

**Example**

The image defined in the external file will be clipped.

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'>
   </v:vmlframe>
```

---

## msdn online vml colormode attribute
`msdn-online-vml-colormode-attribute.md`

					

					

Ekstrüzyon rengi modunu belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* colormode=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .colormode="*ifadesi*"

.colormode* ifadesi=*öğesi

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Otomatik | Ekstrüzyon renginin şeklin dolgu rengiyle aynı olduğunu belirtir. Temerrüt. | 
| töre | Ekstrüzyonun [Color](color-attribute--extrusion--vml.html)özniteliğinin rengi olacağını belirtir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml colors attribute
`msdn-online-vml-colors-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines multiple colors for a gradient fill. Read/write. **IVgGradientColorArray**.

**Applies To**

**Tag Syntax**

<v: *element* colors=" *expression* ">

**Script Syntax**

*element* .colors="*expression*"

*expression*=*element*.colors

**Remarks**

Used to define an array consisting of paired values of percentages ([VgFraction](msdn-online-vml-vgfraction-data-type.html)) and color ([VgColor](msdn-online-vml-ivgcolor.html)). The array creates a blended fill using each point in the array, starting at 0% (defined by **Color**) and ending at 100% (defined by **Color2**). Intermediate colors along the way can be defined by assigning a color value to a percentage. The percent and color pair are not separated by a comma, but pairs are separated from each other by commas.

VML Standard Attribute

**Example**

The shape has a gradient fill consisting of four colors, starting with red, blending to yellow, then green, and finallyblue.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="gradient" color="red" color2="blue"
   colors="30% yellow,70% green"/>
   </v:shape>
```

---

## msdn online vml connectangles attribute
`msdn-online-vml-connectangles-attribute.md`

					

					

Eğrilerin şeklin bağlantı noktalarına bağlanacağı açıyı belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:connectangles=" *ifadesi* ">

              **Açıklamalar**

Bağlantı açıları, virgülle ayrılmış açı değerlerinden oluşan bir dizeyle tanımlanır. Varsayılan değer **Null** dizesidir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml connectlocs attribute
`msdn-online-vml-connectlocs-attribute.md`

					

					

Bir yol üzerindeki bağlantı noktalarının konumunu tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:connectlocs=" *ifadesi* ">

              **Açıklamalar**

Bağlantı noktaları, virgülle ayrılmış x ve y değerleri çiftlerinden oluşan bir dizeyle tanımlanır. Varsayılan değer **Null** dizesidir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml connectortype attribute
`msdn-online-vml-connectortype-attribute.md`

					

					

Şekilleri birleştirmek için kullanılan bağlayıcı türünü gösterir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:connectortype=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| hiç kimse | Bağlayıcı yok. | 
| düz | Temerrüt. Düz bir bağlayıcı. | 
| dirsek | Dirsek şeklinde bir bağlayıcı. | 
| kıvrımlı | Eğri bağlayıcı. | 

Bu öznitelik, grafik düzenleyicinin kural altyapısı tarafından da kullanılabilir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil, bağlayıcı olarak düz bir çizgi kullanır.

```
   <v:rect id=myrect fillcolor="red" o:connectortype="straight"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml connecttype attribute
`msdn-online-vml-connecttype-attribute.md`

					

					

Şekilleri diğer şekillere eklemek için kullanılan bağlantı noktalarının türünü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:connecttype=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| hiç kimse | Bağlantı sitesi yok. Temerrüt. | 
| Rect | Üst, alt, sol ve sağ kenarların orta noktalarında standart dört bağlantı noktası. | 
| Segment | Şeklin düzenleme noktaları kullanılır. Düzenleme noktaları, bir şeklin parçalarını seçmek için kullanılan grafik düzenleyicideki siyah noktalardır. | 
| töre | Özel bağlantı konumları dizisi. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml control1 attribute
`msdn-online-vml-control1-attribute.md`

					

					

Bezier eğrisinin ilk denetim noktasını tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* control1=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .control1="*ifadesi*"

.control1* ifadesi=*öğesi

              **Açıklamalar**

Üst öğenin koordinat alanında bir küp bezier eğrisinin ilk denetim noktasını tanımlar. Üst öğe bir VML öğesi değilse, varsayılan [birim](msdn-online-vml-units.html) bir pikseldir (ancak in, cm, mm, pt, pc de belirtilebilir). Varsayılan değer 10,10'dur.

VML Standart Özniteliği

              **Örnek**

Eğri gülümsüyor. Soldan başlar ve sağda biter. İki kontrol noktası, bir gülümsemenin görünümünü vermek için eğriyi aşağı çekmek için yol boyunca yer almaktadır.

```
   <v:curve id="mycurve"
   from="10pt,10pt" to="100pt,10pt"
   control1="40pt,10pt" control2="70pt,10pt">
   </v:curve>
```

---

## msdn online vml control2 attribute
`msdn-online-vml-control2-attribute.md`

					

					

Bezier eğrisinin ikinci denetim noktasını tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* control2=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .control2="*ifadesi*"

.control2* ifadesi=*öğesi

              **Açıklamalar**

Üst öğenin koordinat alanında bir küp bezier eğrisinin ikinci denetim noktasını tanımlar. Üst öğe bir VML öğesi değilse, varsayılan [birim](msdn-online-vml-units.html) bir pikseldir (ancak in, cm, mm, pt, pc de belirtilebilir). Varsayılan değer 20.0'dır.

VML Standart Özniteliği

              **Örnek**

Eğri gülümsüyor. Soldan başlar ve sağda biter. İki kontrol noktası, bir gülümsemenin görünümünü vermek için eğriyi aşağı çekmek için yol boyunca yer almaktadır.

```
   <v:curve id="mycurve"
   from="10pt,10pt" to="100pt,10pt"
   control1="40pt,10pt" control2="70pt,10pt">
   </v:curve>
```

---

## msdn online vml coordorigin attribute
`msdn-online-vml-coordorigin-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the coordinate unit origin of the rectangle that bounds a shape. Read/write. [IVgVector2D](msdn-online-vml-ivgvector2d-data-type.html).

**Applies To**

**Tag Syntax**

<v: *element* coordorigin=" *expression* ">

**Script Syntax**

*element* .coordorigin="*expression*"

*expression*=*element*.coordorigin

**Remarks**

If not specified, the origin coordinates are (0,0) at the top left corner of the shape bounding box.

The x value of **CoordSize** is added to the x value of **CoordOrigin** to determine the range of the horizontal values. For example,if the x value of **CoordOrigin** is -100 and the x value of **CoordSize** is 200, the horizontal units will range from -100 to +100. If the x value of **CoordOrigin** is 100 and the x value of **CoordSize** is 200, the horizontal units will range from 100 to 300, all within the bounding box. The same is true for the y values.

Note that this attribute is a vector and that the units are the same type of unit as [CoordSize](msdn-online-vml-coordsize-attribute.html) .

In scripting, because this is a 2-D vector, you can access the x and y values separately, and can also determine the type of units expected.

*VML Standard Attribute*

**Example**

The center of the bounding box will be the origin (0,0) of the path for the shape. Because **CoordOrigin** is "-500 -500" and **CoordSize** is "1000 1000", the horizontal and vertical units will range from -500 to +500. The left and top corner of the path will be at the center of the bounding box defined by the left and top points as defined by **Style**.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
[CoordOrigin Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb229664(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml coordsize attribute
`msdn-online-vml-coordsize-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the horizontal and vertical units of the rectangle that bounds a shape. Read/write. [IVgVector2D](msdn-online-vml-ivgvector2d-data-type.html).

**Applies To**

**Tag Syntax**

<v: *element* coordsize=" *expression* ">

**Script Syntax**

*element* .coordsize="*expression*"

*expression*=*element*.coordsize

**Remarks**

If not specified, the coordinate size is the same as the bounding box of the shape.

Note that this attribute is a vector and that the units are relative to the length and width of the bounding rectangle.

Also note that mapping between **coordsize** and the bounding box can be made anisotropic. Make sure that the **coordsize width** and **coordsize height** is the same as the **style width** and **height** if you don't want to distort the shape.

In scripting, because this is a 2-D vector, you can access the x and y values separately, and can also determine the type of units expected.

*VML Standard Attribute*

**Example**

The shape is 100 points high and 100 points wide, but each horizontal and vertical unit in the coordinate space is 1/10 of a point.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="0 0" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
[CoordSize Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb229665(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml cropbottom attribute
`msdn-online-vml-cropbottom-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the percentage of picture removal from the bottom side. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<v: *element* cropbottom=" *expression* ">

**Script Syntax**

*element* .cropbottom="*expression*"

*expression*=*element*.cropbottom

**Remarks**

The amount of cropping can range from -1.0 to 1.0. The default value is 0. Note that a value of 1 will display no picture at all. Negative values will result in the picture being squeezed inward from the edge being cropped (the empty space between the picture and the cropped edge will be filled by the fill color of the shape). Positive values less than 1 will result in the remaining picture being stretched to fit the shape.

VML Standard Attribute

**Example**

No image will be displayed because the image is 100% cropped from the bottom.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata cropbottom="1" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml cropleft attribute
`msdn-online-vml-cropleft-attribute.md`

					

					

Sol taraftan resim kaldırma yüzdesini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* cropleft=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .cropleft="*ifadesi*"

.cropleft* ifade=*öğesi

              **Açıklamalar**

Kırpma miktarı -1,0 ile 1,0 arasında değişebilir. Varsayılan değer 0'dır. 1 değerinin hiç resim görüntülemeyeceğini unutmayın. Negatif değerler, resmin kenardan içeri doğru sıkıştırılmasının kırpılmasıyla sonuçlanır (resim ile kırpılan kenar arasındaki boş boşluk şeklin dolgu rengiyle doldurulur). 1'den küçük pozitif değerler, kalan resmin şekle sığacak şekilde genişletilmesine neden olur.

VML Standart Özniteliği

              **Örnek**

Resmin 20% sol tarafta kaldırılır ve kalan resim şekle uyacak şekilde uzatılır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata cropleft=".2" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml cropping attribute
`msdn-online-vml-cropping-attribute.md`

					

					

Düzenleyicide kırpmaya izin verilip verilmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* cropping=" *ifadesi* ">

              **Açıklamalar**

True , grafik düzenleyicide kırpmaya izin verilmez. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml cropright attribute
`msdn-online-vml-cropright-attribute.md`

					

					

Sağ taraftan resim kaldırma yüzdesini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* cropright=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .cropright="*ifadesi*"

.cropright* ifade=*öğesi

              **Açıklamalar**

Kırpma miktarı -1,0 ile 1,0 arasında değişebilir. Varsayılan değer 0'dır. 1 değerinin hiç resim görüntülemeyeceğini unutmayın. Negatif değerler, resmin kenardan içeri doğru sıkıştırılmasının kırpılmasıyla sonuçlanır (resim ile kırpılan kenar arasındaki boş boşluk şeklin dolgu rengiyle doldurulur). 1'den küçük pozitif değerler, kalan resmin şekle sığacak şekilde genişletilmesine neden olur.

VML Standart Özniteliği

              **Örnek**

Resim sağ taraftan genişliğin 20% kadar sıkılır. Resim ile sağ kenar arasındaki boş boşluk, şeklin dolgu rengiyle doldurulur.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="blue"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata cropright="-.2" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml croptop attribute
`msdn-online-vml-croptop-attribute.md`

					

					

Üst taraftan resim kaldırma yüzdesini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* croptop=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .croptop="*ifadesi*"

.croptop* ifade=*öğesi

              **Açıklamalar**

Kırpma miktarı -1,0 ile 1,0 arasında değişebilir. Varsayılan değer 0'dır. 1 değerinin hiç resim görüntülemeyeceğini unutmayın. Negatif değerler, resmin kenardan içeri doğru sıkıştırılmasının kırpılmasıyla sonuçlanır (resim ile kırpılan kenar arasındaki boş boşluk şeklin dolgu rengiyle doldurulur). 1'den küçük pozitif değerler, kalan resmin şekle sığacak şekilde genişletilmesine neden olur.

VML Standart Özniteliği

              **Örnek**

Resim, şeklin altındaki dar bir sliver içine sıkıştırılır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata croptop="-.8" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml dashstyle attribute
`msdn-online-vml-dashstyle-attribute.md`

					

					

Bir vuruş için nokta ve tire desenini belirtir. Okuma/yazma. VgLineDashStyle .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* dashstyle=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .dashstyle="*ifadesi*"

.dashstyle* ifade=*öğesi

              **Açıklamalar**

Değerler şunlardır:

- Düz (varsayılan)
- ShortDash
- ShortDot
- ShortDashDot
- ShortDashDotDot
- Nokta
- Atmak
- LongDash
- DashDot
- LongDashDot
- LongDashDotDot

              **DashStyle** özniteliği, kullanıcının özel tanımlı bir tire deseni belirtmesine olanak tanır. Bu işlem bir dizi sayı kullanılarak yapılır. Tire stilleri, tirenin uzunluğu (vuruşun çizilmiş kısmı) ve tireler arasındaki boşluğun uzunluğu bakımından tanımlanır. Uzunluklar çizgi genişliğine göredir: "1" uzunluğu çizgi genişliğine eşittir. 
              **EndCap** stili her tireye uygulanır, ok stili uygulanmaz. Dize önce tirenin uzunluğunu, ardından boşluğun uzunluğunu tanımlar. Bu, karmaşık tire stilleri oluşturmak için tekrarlanabilir. Dize her zaman bir çift sayı içermelidir; tek sayı içeriyorsa, son sayı göz ardı edilebilir.

Aşağıdaki tabloda bazı tipik değerler ve hedeflenen etkinin açıklaması listelanmaktadır. "0", dört kat simetrik olması gereken bir nokta anlamına gelir (yuvarlak uç caps ile bir daire olmalıdır). Çizgi uç üst sınırı "düz" ise, görüntüleyici mümkün olduğunda yerleşik bir işletim sistemi tiresi seçmelidir (başka bir deyişle, çizmesi hızlı olan bir şey).). Aşağıdaki tabloda bazı örnekler gösterilmektedir.

| DashStyle | Açıklama | 
|---|---|
| "2 2" | Kısa çizgiler. Her tire ve arasındaki boşluk çizginin genişliğinin iki katıdır. | 
| "0 2" | Nokta. arasındaki boşluk, çizginin iki katı genişliktedir. | 
| "2 2 0 2" | Kısa tire nokta. | 
| "2 2 0 2 0 2" | Kısa tire nokta nokta. | 
| "1 2" | Nokta. Her tire çizginin genişliği, her boşluk ise çizginin genişliğinin iki katıdır. | 
| "4 2" | Atmak. Her tire çizginin genişliğinin dört katıyken, her boşluk çizginin genişliğinin iki katıdır. | 
| "8 2" | Uzun çizgi. | 
| "4 2 1 2" | Çizgi nokta. | 
| "8 2 1 2" | Uzun tire nokta. | 
| "8 2 1 2 1 2" | Uzun tire nokta nokta. | 

VML Standart Özniteliği

              **Örnek**

Şekil, değişen tireler ve noktalardan oluşan bir tire stiline sahiptir.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200,200,200, 200,1 x e">
   <v:stroke dashstyle="dashdot"/>
   </v:shape>
```

---

## msdn online vml diffusity attribute
`msdn-online-vml-diffusity-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of diffusion of reflected light from an extruded shape. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<o: *element* diffusity=" *expression* ">

**Script Syntax**

*element* .diffusity="*expression*"

*expression*=*element*.diffusity

**Remarks**

This value defines the ratio of incident light to diffused reflected light. Normal values range from 0 to 1. The default value is 0.

If values greater than 1 are specified, unusual effects can result.

*Microsoft Office Extensions Attribute*

---

## msdn online vml direction attribute
`msdn-online-vml-direction-attribute.md`

					

					

Metin kutusundaki metnin yönünü tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="direction: *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| ltr | Metin soldan sağa görüntülenir. Temerrüt. | 
| Rtl | Metin sağdan sola görüntülenir. | 
| Bağlam | MSO-Direction-Altetiketinin "context" değeriyle yazılacağını gösterir. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml distance attribute
`msdn-online-vml-distance-attribute.md`

					

					

Açıklama balonunun bırakma mesafesini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* distance=" *ifadesi* ">

              **Açıklamalar**

Açıklama balonunun bırakma uzaklığı, işaretçi çizgisinin başladığı şeklin kenarından ölçülür ve uzaklık değerinin mutlak uzunluğuna devam eder.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml doubleclicknotify attribute
`msdn-online-vml-doubleclicknotify-attribute.md`

					

					

Şekle çift tıklandığında bir olay iletisi gönderir. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:doubleclicknotify=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer **False**değeridir ve olayın tetiklenmeyeceğini belirtir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil, çift tıklandığında çift tıklama olayını tetikler.

```
   <v:rect id=myrect fillcolor="red" o:doubleclicknotify="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml drop attribute
`msdn-online-vml-drop-attribute.md`

					

					

Açıklama balonunun nereye yerleştirileceğini belirler. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* drop=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- Sayfanın Üstü
- orta
- dip

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml dropauto attribute
`msdn-online-vml-dropauto-attribute.md`

					

					

Belirtme çizgisinin otomatik olarak bırakılıp bırakılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* dropauto=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml edge attribute
`msdn-online-vml-edge-attribute.md`

					

					

Ekstrüzyon kenarlarının belirgin eğimini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* edge=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .edge="*ifadesi*"

.edge* ifadesi=*öğesi

              **Açıklamalar**

Sanal yuvarlatılmış eğimli kenarın boyutunu ayarlar. Varsayılan değer 1 noktadır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml embosscolor attribute
`msdn-online-vml-embosscolor-attribute.md`

					

					

Kabarmış renk efektlerinin rengini tanımlar. Okuma/yazma. VgPercent .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:embosscolor=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .embosscolor="*ifadesi*"

              *ifade*=*öğesi*.embosscolor

              **Açıklamalar**

Değer, dolgularla çalışırken gölge rengin yüzdesidir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml endangle attribute
`msdn-online-vml-endangle-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the endpoint of the arc. Read/write. [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html) .

**Applies To**

**Tag Syntax**

<v: *element* endangle=" *expression* ">

**Script Syntax**

*element* .endAngle="*expression*"

*expression*=*element*.endAngle

**Remarks**

The arc is defined as a stroke drawn along an oval bounded by the **Style** attributes of a shape. The end of the stroke is defined by an angle measured from straight up (12 o'clock) clockwise. The default value is 90 degrees.

*VML Standard Attribute*

**Example**

The arc is smiling. The start point is at the 90-degree point of an oval inscribed inside the shape bounding box. The end point is at the 270-degree point of the oval.

```
   <v:arc id="myarc"
   style="position:relative;top:10;left:10;width:200;height:200"
   startangle="90" endangle="270">
   </v:arc>
```

---

## msdn online vml endarrow attribute
`msdn-online-vml-endarrow-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines an arrowhead for the end of a line. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* endarrow=" *expression* ">

**Script Syntax**

*element* .endarrow="*expression*"

*expression*=*element*.endarrow

**Remarks**

Values include:

- None (default)
- Block
- Classic
- Diamond
- Oval
- Open

*VML Standard Attribute*

**Example**

A line is drawn with a classic arrowhead on the end of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke endarrow="classic"/>
   </v:line>
```

---

## msdn online vml endarrowlength attribute
`msdn-online-vml-endarrowlength-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines an arrowhead length for the end of a line. Read/write. **VgArrowheadLength**.

**Applies To**

**Tag Syntax**

<v: *element* endarrowlength=" *expression* ">

**Script Syntax**

*element* .endarrowlength="*expression*"

*expression*=*element*.endarrowlength

**Remarks**

Values include:

- Short
- Medium (default)
- Long

*VML Standard Attribute*

**Example**

A line is drawn with a short classic arrowhead on the end of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke endarrow="classic" endarrowlength="short"/>
   </v:line>
```

---

## msdn online vml endarrowwidth attribute
`msdn-online-vml-endarrowwidth-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines an arrowhead width for the end of a line. Read/write. **VgArrowheadWidth**.

**Applies To**

**Tag Syntax**

<v: *element* endarrowwidth=" *expression* ">

**Script Syntax**

*element* .endarrowwidth="*expression*"

*expression*=*element*.endarrowwidth

**Remarks**

Values include:

- Narrow
- Medium (default)
- Wide

*VML Standard Attribute*

**Example**

A line is drawn with a wide classic arrowhead on the end of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke endarrow="classic" endarrowwidth="wide"/>
   </v:line>
```

---

## msdn online vml endcap attribute
`msdn-online-vml-endcap-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the cap style for the end of a stroke. Read/write. **VgLineEndCapStyle**.

**Applies To**

**Tag Syntax**

<v: *element* endcap=" *expression* ">

**Script Syntax**

*element* .endcap="*expression*"

*expression*=*element*.endcap

**Remarks**

Values include:

- Flat (default)
- Square
- Round

*VML Standard Attribute*

**Example**

A line is drawn with a flat cap on the end of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke endcap="flat"/>
   </v:line>
```

---

## msdn online vml eqn attribute
`msdn-online-vml-eqn-attribute.md`

					

					

Formül tarafından kullanılan denklemi tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

              [F](msdn-online-vml-f-element.html) ([Formülleri](msdn-online-vml-formulas-element.html)alt öğesi )

etiket sözdizimi

              <v: *öğesi* eqn=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .eqn="*ifadesi*"

.eqn* ifade=*öğesi

              **Açıklamalar**

Denklemler, bir işlemin genel biçimine ve ardından en fazla üç bağımsız değişkene sahip bir metin ifadesinin değerlendirilmesi ile tanımlanır. Her bağımsız değişken aşağıdaki türlerde olabilir:

- ayarlama (örneğin, #2)
- başka bir formül (örneğin, @2)
- sabit sayılar (örneğin, 2)
- önceden tanımlanmış değerler

Aşağıdaki tabloda *v*, *p1* ve *p2* adları verilen isteğe bağlı bağımsız değişkenlerle kullanılabilecek formüller tanımlanabilir. Formül deseni şöyledir:

              <f eqn=" *işlemi* [*v* ] [*p1* ] [*p2* ]"/>

| İşlem | Parametreler | Kesin | Sonuç | Açıklama | 
|---|---|---|---|---|
| Val | 1 | evet | v | Başka bir değerden bir kılavuz değeri tanımlar. | 
| toplam | 3 | evet | v + p1 - p2 | Toplama ve çıkarma için kullanılır. | 
| ürün | 3 | Mermi | v * p1 / p2 | Çarpma ve bölme için kullanılır. | 
| Orta | 2 | (c) | (v + p1)/ 2 | Ortalama. | 
| Abs | 1 | evet | abs(v) | Mutlak değer. | 
| dakika | 2 | evet | min(v,p1) | v ve p1'in daha küçük değeri. | 
| Max | 2 | evet | max(v,p1) | v ve p1'in daha büyük değeri. | 
| eğer | 3 | evet | v > 0 ? p1 : p2 | Koşullu test. | 
| modifikasyon | 3 | Hayır | sqrt(v^2 + p1^2 + p2^2) | Modulus değeri. | 
| atan2 | 2 | Hayır | atan2(p1,v) | Derece cinsinden kutupsal değer * 2^16 (fd birimleri). | 
| günah | 2 | Hayır | v * sin(p1) | Sin, bağımsız değişken derece * 2^16 (fd [birim](msdn-online-vml-units.html)). | 
| Çünkü | 2 | Hayır | v * cos(p1) | Cos, bağımsız değişken derece * 2^16 (fd [birim](msdn-online-vml-units.html)). | 
| cosatan2 | 3 | Hayır | v * cos(atan2(p2,p1)) | Ara hesaplamada tam doğruluğu korur. | 
| sinatan2 | 3 | Hayır | v * sin(atan2(p2,p1)) | Ara hesaplamada tam doğruluğu korur. | 
| Karekök | 1 | Hayır | sqrt(v) | Sonuç pozitiftir ve aşağı yuvarlar. | 
| sumangle | 3 | evet | v + p1 * 2^16 + p2*2^16 | v ölçeği 2^16; p1 ve p2 derecedir. | 
| elips | 3 | Hayır | p2 * sqrt(1-(v/p1)^2) | Elips. | 
| taba rengi | 2 | Hayır | v * tan(p1) | Tanjant, derece cinsinden bağımsız değişken * 2^16 (fd [birim](msdn-online-vml-units.html)). | 

Denklemin yalnızca işlem ve sayılardan oluştuğuna dikkat edin; matematiksel simgeler atlanır. Örneğin, denklem

eqn="sum 5 9 3"

eşdeğerini verir

5 + 9 - 3

11'in döndürülen değeri için. İşlenenler eksikse, değer kullanılmaz. Mesela

eqn="sum 5 9"

eşdeğerini verir

5 + 9

ve eksik işleneni yoksayar.

VML Standart Özniteliği

              **Örnek**

Aşağıdaki formül 6 sonucunu verir (her iki sayının toplamı 2'ye bölünür), bu ilk formülse "@0" simgesiyle alınabilir.

```
    <v:f eqn="mid 5 7"/>
```

---

## msdn online vml extrusionok attribute
`msdn-online-vml-extrusionok-attribute.md`

					

					

Ekstrüzyon görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:extrusionok=" *ifadesi* ">

              **Açıklamalar**

False yol ekstrüzyona sahip olamaz. Varsayılan değer True . Bu öznitelik, üst veya **Ekstrüzyon** öğesindeki diğer tüm ekstrüzyon özniteliklerini geçersiz kılar.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml facet attribute
`msdn-online-vml-facet-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the number of facets used to describe curved surfaces of an extrusion. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<o: *element* facet=" *expression* ">

**Script Syntax**

*element* .facet="*expression*"

*expression*=*element*.facet

**Remarks**

Defines the way that a rendering engine will approximate the extrusion. A lower number will indicate a lower rendering tolerance to the rendering engine and will yield more facets. Higher numbers will make the extrusion appear more faceted. The default value is 30,000.

*Microsoft Office Extensions Attribute*

---

## msdn online vml fillcolor attribute
`msdn-online-vml-fillcolor-attribute.md`

					

					

Şeklin kapalı yolunu dolduran fırça rengini tanımlar. Okuma/yazma. 
              [IVgColor](msdn-online-vml-ivgcolor.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* fillcolor=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .fillcolor="*ifadesi*"

              *ifade*=*öğesi*.fillcolor

              **Açıklamalar**

              **FillColor** değeri, **Fill** öğesinin **Color** özniteliğinden çoğaltılır.

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Dikdörtgenin dolgu rengi kırmızıdır.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
              [FillColor Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229668(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml filled attribute
`msdn-online-vml-filled-attribute.md`

					

					

Kapalı yolun doldurulup doldurulmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* filled=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .filled="*ifadesi*"

              *ifade*=*öğesi*.filled

              **Açıklamalar**

Değer, [Fill](msdn-online-vml-fill-element.html) öğesinin **On** özniteliğinden çoğaltılır.

VML Standart Özniteliği

              **Örnek**

Şekil yolu doldurulur.

```
   <v:shape id="rect01" filled="True"
   strokecolor="red" fillcolor="white"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1;width:20;height:20"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
              [Doldurulmuş Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229669(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml fillok attribute
`msdn-online-vml-fillok-attribute.md`

					

					

Dolgu görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* fillok=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .fillok="*ifadesi*"

.fillok* ifade=*öğesi

              **Açıklamalar**

False yol doldurulamaz. Varsayılan değer True . Bu öznitelik, üst öğedeki veya **Fill** öğesindeki diğer tüm dolgu özniteliklerini geçersiz kılar.

VML Standart Özniteliği

              **Örnek**

Yol doldurulmayacak.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:1;left:1;width:50;height:50">
   <v:path id="myPath" fillok="False" v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```

---

## msdn online vml filltype attribute
`msdn-online-vml-filltype-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the type of fill used for the background of a stroke. Read/write. **VgFillType**.

**Applies To**

**Tag Syntax**

<v: *element* filltype=" *expression* ">

**Script Syntax**

*element* .filltype="*expression*"

*expression*=*element*.filltype

**Remarks**

Values include:

| DashStyle | Description | 
|---|---|
| Solid | The fill pattern is solid. Default value. | 
| Tile | The fill image is tiled. | 
| Pattern | The fill image is stretched to form a pattern. | 
| Frame | The fill image becomes a border for the shape. | 

*VML Standard Attribute*

**Example**

The stroke of the shape has a tiled texture created from the cylinder.gif image.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke width="5pt" filltype="tile" src="cylinder.gif"/>
   </v:shape>
```

---

## msdn online vml fitpath attribute
`msdn-online-vml-fitpath-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines whether the text fits the path of a shape. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* fitpath=" *expression* ">

**Script Syntax**

*element* .fitpath="*expression*"

*expression*=*element*.fitpath

**Remarks**

If **True**, sizes the text to fill the path it lies out on. The default is **False**.

*VML Standard Attribute*

**Example**

The text will fit the path.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text" fitpath="True"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml fitshape attribute
`msdn-online-vml-fitshape-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines whether the text fits bounding box of a shape. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* fitshape=" *expression* ">

**Script Syntax**

*element* .fitshape="*expression*"

*expression*=*element*.fitshape

**Remarks**

If **True**, stretches the text out to the edges of the box that defines the entire shape. The default is **False**.

*VML Standard Attribute*

**Example**

The text will stretch to fit the shape.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text" fitshape="True"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml flip attribute
`msdn-online-vml-flip-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Switches the orientation of a shape. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="flip: *expression* ">

**Script Syntax**

*element* .style.flip="*expression*"

*expression*=*element*.style.flip

**Remarks**

Values include:

| Value | Description | 
|---|---|
| x | Flip along the y-axis, reversing the x-coordinates. | 
| y | Flip along the x-axis, reversing the y-coordinates. | 
| xy | Flip along both the y- and x-axis. | 
| yx | Flip along both the x- andy-axis. | 

*VML Standard Attribute*

**See Also**

**Example**

The shape is flipped along the *y* -axis by reversing the *x* -coordinates.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;flip:x">
   </v:rect>
```
[Flip Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb229670(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml focus attribute
`msdn-online-vml-focus-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the center of a linear gradient fill. Read/write. **VgFraction**.

**Applies To**

**Tag Syntax**

<v: *element* focus=" *expression* ">

**Script Syntax**

*element* .focus="*expression*"

*expression*=*element*.focus

**Remarks**

Defines the center starting position of the blend. Values range from 100% to -100%. The default value is 0. A value of 100% (or -100%) will shift the focus so that the direction of the blend will reverse (in effect reversing **Color** and **Color2**). A value of 50% will change the blend so that **Color** is at both ends and **Color2** is in the middle. A value of -50% will change the blend so that **Color2** is at both ends and **Color** is in the middle.

*VML Standard Attribute*

**Example**

The gradient focus of the fill is shifted so that red (**Color**) will be a band in the center of the shape and that the top and bottom will be blue (**Color2**).

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="gradient" color="red" color2="blue"
   method="linear" focus="-50%"/>
   </v:shape>
```

---

## msdn online vml focusposition attribute
`msdn-online-vml-focusposition-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the center of a radial gradient. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* focusposition=" *expression* ">

**Script Syntax**

*element* .focusposition="*expression*"

*expression*=*element*.focusposition

**Remarks**

Specifies the center positionfor radial gradients. The vector is a fraction of the width and height of the shape. The first is a percentage of the fill to the left edge; the second is a percentage of the fill to the top. The default value is 0,0. To position a radial fill at the center of a shape, use the value of 50%,50%.

*VML Standard Attribute*

**Example**

The radial fill will be centered so that blue will start in the center and radiate outward, gradually changing to red by the time it reaches the outside edges and corners.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill type="GradientRadial" color="red" color2="blue"
   focusposition="50%,50%"/>
   </v:shape>
```

---

## msdn online vml focussize attribute
`msdn-online-vml-focussize-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the focus size for radial fills. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* focussize=" *expression* ">

**Script Syntax**

*element* .focussize="*expression*"

*expression*=*element*.focussize

**Remarks**

The values are fractions of the width and height of the shape. The first is a percentage of the fill to the right edge of the shape and the second is a percentage of the fill to the bottom of the shape. The default value is 0,0. A **FocusSize** value of 100%,100% and a **FocusPosition** of 0,0 would make Color2 dominate the blend completely. Small values of around 10%,10% are recommended for balanced blends.

*VML Standard Attribute*

**Example**

The radial fill will create a blend starting in the center as blue and becoming red on all four edges. The center of the blend is defined by **FocusPosition** and the size of the inner starting color is determined by **FocusSize**.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l1,200, 200,200, 200,1 x e">
   <v:fill type="gradientradial" color="red" color2="blue"
   focusposition=".5,.5" focussize=".1,.1"/>
   </v:shape>
```

---

## msdn online vml font attribute
`msdn-online-vml-font-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies a compound value of font attributes. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="font: *expression* ">

**Script Syntax**

*element* .style.font="*expression*"

*expression*=*element*.style.font

**Remarks**

Defines the attributes of a font, including family, style, weight, size, and variant. The order of definitions in the string is: **font-style**, **font-variant**, **font-weight**, **font-size**, **line-height**, and **font-family**. The values are the same as the standard HTML style attributes.

*VML Standard Attribute*

**Example**

The font of the textpath text is italic, small-caps, bold, 36 point Arial.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:italic small-caps bold 36pt Arial"/>
   </v:line>
```

---

## msdn online vml font family attribute
`msdn-online-vml-font-family-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the family of the textpath font. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="font-family: *expression* ">

**Script Syntax**

*element* .style.fontfamily="*expression*"

*expression*=*element*.style.fontfamily

**Remarks**

Defines the font name. Specific names such as Arial can be used or generic types such as serif, sans-serif, cursive, fantasy, or monospace. The values are the same as the standard HTML style attributes.

*VML Standard Attribute*

**Example**

The font family of the text is Arial.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml font size attribute
`msdn-online-vml-font-size-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the size of the font. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="font-size: *expression* ">

**Script Syntax**

*element* .style.fontsize="*expression*"

*expression*=*element*.style.fontsize

**Remarks**

The font size is defined in points. The values are the same as the standard HTML style attributes.

*VML Standard Attribute*

**Example**

The font size is 36 points.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml font style attribute
`msdn-online-vml-font-style-attribute.md`

					

					

Yazı tipi için eğim miktarını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="font-style: *ifade* ">

              **Betik Sözdizimi**

              *öğesi* .style.fontstyle="*ifadesi*"

.style.fontstyle* ifade=*öğesi

              **Açıklamalar**

Değerler şunlardır:

- normal (varsayılan)
- Eğik
- italik

Çoğu tarayıcı, eğik olarak italik olarak işlenir. Değerler, standart HTML stili öznitelikleriyle aynıdır.

VML Standart Özniteliği

              **Örnek**

Yazı tipi italiktir (eğimli).

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:italic normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml font variant attribute
`msdn-online-vml-font-variant-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the variant style of a font. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="font-variant: *expression* ">

**Script Syntax**

*element* .style.fontvariant="*expression*"

*expression*=*element*.style.fontvariant

**Remarks**

The values are:

- normal (default)
- small-caps

The values are the same as the standard HTML style attributes.

*VML Standard Attribute*

**Example**

The font is rendered as small capital letters.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal small-caps normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml font weight attribute
`msdn-online-vml-font-weight-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the thickness of the letters of the font. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="font-weight: *expression* ">

**Script Syntax**

*element* .style.fontweight="*expression*"

*expression*=*element*.style.fontweight

**Remarks**

The values are the same as the standard HTML style attributes. Values include:

| Value | Description | 
|---|---|
| normal | Normal. Default. | 
| bold | Bold. | 
| bolder | Heavier than normal. | 
| lighter | Lighter than normal. | 
| 100 | At least as light as the 200 weight. | 
| 200 | At least as bold as the 100 weight and at least as light as the 300 weight. | 
| 300 | At least as bold as the 200 weight and at least as light as the 400 weight. | 
| 400 | Normal. | 
| 500 | At least as bold as the 400 weight and at least as light as the 600 weight. | 
| 600 | At least as bold as the 500 weight and at least as light as the 700 weight. | 
| 700 | Bold. | 
| 800 | At least as bold as the 700 weight and at least as light as the 900 weight. | 
| 900 | At least as bold as the 800 weight. | 

*VML Standard Attribute*

**Example**

The font weight is bold.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal bold 36pt Arial"/>
   </v:line>
```

---

## msdn online vml forcedash attribute
`msdn-online-vml-forcedash-attribute.md`

					

					

Bir şeklin çizgisi veya dolgusu olmadığında şekli çizmek için kesikli ana hat kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:forcedash=" *ifadesi* ">

              **Açıklamalar**

Microsoft PowerPoint yer tutucuları tarafından, bir şekil için çizgi ve dolgu olmadığında kesikli ana hat çizmek için kullanılır. Varsayılan değer False . True , yer tutucuyu belirtmek için kesikli ana hat kullanılır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Çizgi veya dolgu yoksa şekli işlemek için kesikli çizgi kullanılır.

```
   <v:rect id=myrect fillcolor="red" o:forcedash="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml foredepth attribute
`msdn-online-vml-foredepth-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of forward extrusion. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<o: *element* foredepth=" *expression* ">

**Script Syntax**

*element* .foredepth="*expression*"

*expression*=*element*.foredepth

**Remarks**

Forward extrusion is the amount of extrusion that appears to be in front of the shape. The default units are in points and the default value is 0.

*Microsoft Office Extensions Attribute*

---

## msdn online vml gain attribute
`msdn-online-vml-gain-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the intensity of all colors in an image. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<v: *element* gain=" *expression* ">

**Script Syntax**

*element* .gain="*expression*"

*expression*=*element*.gain

**Remarks**

This attribute defines how bright the color white is, affecting all other colors. Values range from 0 to infinity. The default value is 1.0. A value of 0 displays no image. Values greater than 1 lighten the picture and values less than 1 make the picture seem grayer.

This attribute can be used to create interesting effects.

*VML Standard Attribute*

**Example**

The image will be displayed with all the colors tending toward gray.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata gain=".5" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml gamma attribute
`msdn-online-vml-gamma-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of contrast for an image. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<v: *element* gamma=" *expression* ">

**Script Syntax**

*element* .gamma="*expression*"

*expression*=*element*.gamma

**Remarks**

Decreasing the gamma below 1 modifies an image to make it more contrasty, while values greater than 1 decrease the contrast. Useful values are from 0.3 to about 3. The default value is 0.

*VML Standard Attribute*

**Example**

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata gamma=".7" src="gamera.jpg"/>
   </v:shape>
```

---

## msdn online vml gap attribute
`msdn-online-vml-gap-attribute.md`

					

					

Belirtme çizgisinin açıklama balonunun sınırlayıcı dikdörtgeninden uzaklığı tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* gap=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer, bir inçteki emüs sayısının on ikide biridir.

Microsoft Office Uzantıları Özniteliği

              **Ayrıca Bkz.**

---

## msdn online vml gradientshapeok attribute
`msdn-online-vml-gradientshapeok-attribute.md`

					

					

Gradyan yolun yinelenen eşmerkezli yollardan oluşturulup oluşturulmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* gradientshapeok=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .gradientshapeok="*ifadesi*"

.gradientshapeok* ifade=*öğesi

              **Açıklamalar**

True yol, gradyanın yinelenen şekli olarak yolu kullanan eşmerkezli gradyan dolgusu ile doldurulur. Varsayılan değer **False**'dir.

VML Standart Özniteliği

              **Örnek**

Yol, yinelenen dikdörtgenlerden oluşan eşmerkezli gradyan dolgusu ile doldurulur.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:path gradientshapeok="True"/>
   </v:shape>
```

---

## msdn online vml grayscale attribute
`msdn-online-vml-grayscale-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether a picture will be displayed in grayscale mode. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* grayscale=" *expression* ">

**Script Syntax**

*element* .grayscale="*expression*"

*expression*=*element*.grayscale

**Remarks**

If **True**, the picture will be displayed in grayscale instead of color. The default is **False**.

The value is based according to CCIR recommendation 709, which favors more green weight and produces more pleasing results for natural color.

*VML Standard Attribute*

**Example**

The image will be displayed in grayscale instead of color.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:300;height:200"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:imagedata grayscale="True" src="kids.jpg"/>
   </v:shape>
```

---

## msdn online vml grouping attribute
`msdn-online-vml-grouping-attribute.md`

					

					

Şekillerin düzenleyicide gruplandırılıp gruplandırılamayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* grouping=" *ifadesi* ">

              **Açıklamalar**

True , bir düzenleyicideki gruplandırma seçeneği soluk görünür ve şekillerin gruplandırılmayabileceğini gösterir. Varsayılan değer False ' dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml height attribute
`msdn-online-vml-height-attribute.md`

					

					

Şeklin yüksekliğini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="height: *ifade* ">

              **Betik Sözdizimi**

              *öğesi* .style.height="*ifadesi*"

.style.height* ifadesi=*öğesi

              **Açıklamalar**

              **Height** özniteliği, stiller için standart HTML **Height** özniteliğine benzer.

Birimler üst öğeye eşlenebilir veya mutlak birimlerde olabilir.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Otomatik | Bir öğenin sayfanın akışındaki varsayılan konumu. | 
| birimler | Mutlak birim belirleyicisi (cm, mm, in, pt, pc veya px) veya göreli birim belirleyicisi (em veya ex) olan bir sayı. Birim belirtilmemişse piksel (piksel) varsayılır. | 
| Yüzde | Üst nesnenin yüksekliğinin yüzdesi olarak ifade edilen değer. | 

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Şeklin yüksekliği 30 olarak ayarlanır.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:30">
   </v:rect>
```
              [Height Özniteliği Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229671(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml hr attribute
`msdn-online-vml-hr-attribute.md`

					

					

Şeklin yatay bir kural olduğunu belirtir. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hr=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False . True şekil yatay bir kuraldır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hralign attribute
`msdn-online-vml-hralign-attribute.md`

					

					

Yatay kuralın hizalamasını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hralign=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Sol | Kural sol kenar boşluğuyla birlikte temizleniyor. Varsayılan değer. | 
| Orta | Kural sayfada ortalanır. | 
| Sağ | Kural sağ kenar boşluğuyla temizleniyor. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hrheight attribute
`msdn-online-vml-hrheight-attribute.md`

					

					

Yatay kuralın kalınlığını tanımlar. Okuma/yazma. 
              **VgLength**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hrheight=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer 0'dır. Varsayılan birimler noktadır. 
              **HRHeight** özniteliği, standart HTML **HRSize** özniteliğine benzer.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hrnoshade attribute
`msdn-online-vml-hrnoshade-attribute.md`

					

					

Yatay bir kuralın 3-B gölgelendirme ile görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hrnoshade=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False . True yatay kural 3-B gölgelendirmeye sahiptir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hrpct attribute
`msdn-online-vml-hrpct-attribute.md`

					

					

Yatay kuralın uzunluğunu sayfa genişliğinin yüzdesi olarak tanımlar. Okuma/yazma. VgFraction .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hrpct=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer 0'dır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hrstd attribute
`msdn-online-vml-hrstd-attribute.md`

					

					

Şeklin standart bir yatay kural olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hrstd=" *ifadesi* ">

              **Açıklamalar**

              [İk](msdn-online-vml-hr-attribute.html)**True**olarak tanımlanmışsa kullanılır. Varsayılan değer False ' dir. True , standart bir yatay kural görüntülenir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml hrwidth attribute
`msdn-online-vml-hrwidth-attribute.md`

					

					

Yatay kuralın uzunluğunu tanımlar. Okuma/yazma. 
              **VgLength**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:hrwidth=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer 0'dır. Varsayılan birimler pikseldir. 
              **HRWidth** özniteliği, standart HTML **HRWidth** özniteliğine benzer. Bir kuralın genişliğini sayfa genişliğinin yüzdesi olarak ifade etmek istiyorsanız [HRPct](msdn-online-vml-hrpct-attribute.html) özniteliğini kullanın.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml imagealignshape attribute
`msdn-online-vml-imagealignshape-attribute.md`

					

					

Vuruş görüntüsünün hizalamasını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

<v:

element *imagealignshape="* ifadesi *">*

              **Betik Sözdizimi**

öğesi *.imagealignshape=" ifadesi"*

expression*=*öğesi*.imagealignshape*

              **Açıklamalar**

True , resmi şekille hizalayın, aksi takdirde görüntüyü pencereyle hizalayın. Varsayılan değer True .

VML Standart Özniteliği

              **Örnek**

Resim pencereyle hizalanır.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red" strokeweight="20pt"
   style="top:20;left:20;width:300;height:300"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke imagealignshape="false" width="5pt" filltype="tile" src="cylinder.gif"/>
   </v:shape>
```

---

## msdn online vml imageaspect attribute
`msdn-online-vml-imageaspect-attribute.md`

					

					

Vuruş görüntüsü en boy oranının nasıl korunacağını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

<v:

element *imageaspect="* ifadesi *">*

              **Betik Sözdizimi**

öğesi *.imageaspect=" ifadesi"*

expression*=*öğesi*.imageaspect*

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Yok saymak | En önemli sorunları yoksayın. | 
| En Azından | Görüntü en az ImageSizekadar büyüktür. | 
| En Çok | Görüntü, ImageSizedeğerinden büyük değildir. | 

Her durumda **ImageSize** özniteliği görüntünün yönünü korumak için ayarlanır.

VML Standart Özniteliği

              **Örnek**

Vuruş resmi en az görüntü boyutu kadar büyük olacaktır.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke imageaspect="AtLeast"/>
   </v:shape>
```

---

## msdn online vml imagesize attribute
`msdn-online-vml-imagesize-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the size of the image for the stroke. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* imagesize=" *expression* ">

**Script Syntax**

*element* .imagesize="*expression*"

*expression*=*element*.imagesize

**Remarks**

Default is the size of the image.

*VML Standard Attribute*

**Example**

The stroke image will be a 10-by-10 point size.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke imagesize="10pt,10pt"/>
   </v:shape>
```

---

## msdn online vml inset attribute
`msdn-online-vml-inset-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies inner margin values for textbox text. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* inset=" *expression* ">

**Script Syntax**

*element* .inset="*expression*"

*expression*=*element*.inset

**Remarks**

The internal text margin value is specified as a string containing four values, each separated by commas or spaces. The values measure inset from the left, top, right, and bottom edges of the box specified by the [TextBoxRect](msdn-online-vml-textboxrect-attribute.html) attribute of **Path**. Missing values are set to the default, which is "0.1in, 0.05in, 0.1in, 0.05in".

For rotated shapes in browsers that do not support rotation, the bounding box will snap to the closest multiple of 90 degrees.

*VML Standard Attribute*

**Example**

The textbox will have an inset margin of 10 pixels.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:10pt;left:10pt;width:50pt;height:50pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:textbox id="mytextbox" inset="10px, 10px, 10px, 10px">
   VML
   </v:textbox/>
   </v:shape>
```

---

## msdn online vml insetmode attribute
`msdn-online-vml-insetmode-attribute.md`

					

					

Uygulamanın özel inset değerlerine nasıl izin verileceğini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:insetmode=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- Otomatik
- özel (varsayılan)

Değer otomatik ise, özel iç değere izin verilmez ve uygulama metin kutusunun iç metin kenar boşluğunu belirler.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml introduction
`msdn-online-vml-introduction.md`

					

					

Bu belge, Microsoft Office 2000 ile birlikte gönderilen Vektör İşaretlemeyi Dili'nin (VML) uygulanmasına yönelik eksiksiz bir başvuru sağlar. Diğer uygulamalar farklılık gösterebilir. Standart olarak VML hakkında daha fazla bilgi için [VML belirtimi](https://www.w3.org/TR/NOTE-datetime.html) başvurun.

VML bir XML öğeleri kümesi ve her öğe için karşılık gelen öznitelikler olarak tanımlanır. 
              **Shape** öğesi VML'nin temel yapı taşı olduğundan, başvuruyu başlatmak için buraya [ tıklayın.](shape-element--vml.html)

Bu başvuruda birkaç örnek ve tanıtım bulunduğunu unutmayın. Canlı VML'yi görüntülemek için Microsoft Internet Explorer 5.0 veya üzeri yüklü olmalıdır.

Öğeleri ve öznitelikleri HTML'yi genişleten XML etiketleri olarak kullanma hakkındaki bilgilere ek olarak, bu başvuru internet explorer 5 veya üzerinin betiği ve Belge Nesne Modeli özelliklerinin nasıl kullanılacağını gösteren söz dizimi ve örnekler içerir. BEtiği VML ile kullanmak, "anında" öğeler oluşturmanıza ve öznitelikleri gerçek zamanlı olarak işlemenize olanak tanır.

Bu başvurudaki bu örneklerde VBScript ve Javascript kullanılır. Örnekte gösterilenden farklı bir betik dili kullanıyorsanız, tüm öğe ve öznitelik adlarının durumuyla eşleşmeniz gerekir. Başvuru, JavaScript gibi büyük/küçük harfe duyarlı diller için doğru olan betik söz dizimi sağlar. Doğru karakter durumuyla ilgili şüpheleriniz varsa, bir öğenin veya özniteliğin tam durumunu belirlemek üzere VGX.DLL keşfetmek için bir nesne tarayıcısı (OLEView gibi) kullanın. VML XML etiketleri olarak kullanıldığında büyük/küçük harf duyarlılığının, temel belgenizin belge türüne bağlı olduğunu unutmayın. Katı mod kullanıyorsanız! DOCTYPE, öğeler ve öznitelikler büyük/küçük harfe duyarlı olacaktır.

---

## msdn online vml invx attribute
`msdn-online-vml-invx-attribute.md`

					

					

Tutamacın x konumunun ters çevrilip çevrilmediğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* invx=" *ifadesi* ">

              **Açıklamalar**

True ise, **CoordSize**x değerine eklenen **CoordOrigin** x değerinden x değeri çıkarılarak tanıtıcının x konumu tersine çevrilir. Varsayılan değer False değeridir.

Bu öznitelik şunun eşdeğeridir:

coordorigin.x + coordsize.x - h.position.x

VML Standart Özniteliği

---

## msdn online vml invy attribute
`msdn-online-vml-invy-attribute.md`

					

					

Tutamacın y konumunun ters çevrilip çevrilmediğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* invy=" *ifadesi* ">

              **Açıklamalar**

True ise, **CoordSize**y değerine eklenen **CoordOrigin** y değerinden y değeri çıkarılarak tanıtıcının y konumu tersine çevrilir. Varsayılan değer False değeridir.

Bu öznitelik şunun eşdeğeridir:

```
coordorigin.y + coordsize.y - h.position.y
```
VML Standart Özniteliği

---

## msdn online vml ivgadjustments data type
`msdn-online-vml-ivgadjustments-data-type.md`

					

					

Formüllerde kullanılabilecek şekildeki ayarlamaların koleksiyonu. Ayarlamalar geçici yer tutucular olarak veya herhangi bir nedenle değişkenleri kullanmanız için kullanılabilir. Koleksiyonda yalnızca 8 ayarlama vardır.

| Öznitelik | Açıklama | 
|---|---|
| Uzunluk | tamsayı . Ayarlama sayısı. 8'den büyük olamaz. | 
| Madde | uzun . 0'dan 7'ye dizine alınan ayarlama dizisi. Ayarlamaların seyrek olarak belirtilebileceğini unutmayın; yani ara dizi değerleri her zaman doldurulamayabilir. Örneğin, öğe 1, 3 ve 5 öğe(0), öğe(2) ve öğe(4) belirtilen 3 uzunluğunda değerlere sahip olabilir. Bir öğenin var olup olmadığını görmek için Exists özniteliğini kullanın. | 
| Var | IVgTriState. Belirtilen ayarlamanın mevcut olup olmadığını belirler. Bir dizinin kullanılması gerektiğini unutmayın; yani, bir öğenin varlığını almak için exists(item) kullanılmalıdır. | 
| Değer | dize . Her sayı arasında virgül bulunan sayısal değerlerin metin gösterimi. |

---

## msdn online vml ivgcolor
`msdn-online-vml-ivgcolor.md`

					

					

Bir renk belirtir.

| Öznitelik | Açıklama | 
|---|---|
| Dizgi | Dizgi. Rengin metin gösterimi. Aşağıdaki adlandırılmış renk türleri desteklenir: Siyah (#000000)Silver (#C0C0C0)Gri (#808080)Beyaz (#FFFFFF)Maroon (#800000)Kırmızı (#FF0000)Mor (#800080)Fuşya (#FF00FF)Yeşil (#008000)Kireç (#00FF00)Zeytin (#808000)Sarı (#FFFF00)Donanma (#000080)Mavi (#0000FF)Teal (#008080)Su (#00FFFF)
 | 
| Tür | VgColorType. Renk türü. Aşağıdaki türlerden biri: KarışıkRGBTertip etmekAdlı
 | 
| RGB | VgRGBType. Rengin RGB değeri ( Uzun). Yalnızca Type "RGB" ise geçerlidir. | 
| R | tamsayı . Rengin kırmızı bileşeni. 0 ile 255 arasında değişebilir. | 
| G | tamsayı . Rengin yeşil bileşeni. 0 ile 255 arasında değişebilir. | 
| B | tamsayı . Rengin mavi bileşeni. 0 ile 255 arasında değişebilir. |

---

## msdn online vml ivgpoints data type
`msdn-online-vml-ivgpoints-data-type.md`

					

					

Şekli tanımlayan nokta dizisi.

| Değer | Dizgi. Dizinin metin gösterimi. | 
| Uzunluk | Tam sayı. Bu dizideki nokta sayısı. | 
| Madde | IVgVector2D. Belirtilen dizindeki nokta. |

---

## msdn online vml ivgvector2d data type
`msdn-online-vml-ivgvector2d-data-type.md`

					

					

İki **Çift** sayıdan oluşan iki boyutlu bir vektör belirtir.

| Öznitelik | Açıklama | 
|---|---|
| Değer | Dizgi. Her iki vektör numarasının da boşlukla ayrılmış metin gösterimi. | 
| X | Çift. Bu vektörünün X bileşeni. | 
| Y | Çift. Bu vektörünün Y bileşeni. | 
| Tür | VgVectorType. Bu vektör için beklenen birimler. Değerler şunlardır: ÖlçmekUzunlukAngleInDegreesKesirSayıYüzdeTam sayı
 |

---

## msdn online vml joinstyle attribute
`msdn-online-vml-joinstyle-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the join style of a polyline. Read/write. String.

**Applies To**

**Tag Syntax**

<v: *element* joinstyle=" *expression* ">

**Script Syntax**

*element* .joinstyle="*expression*"

*expression*=*element*.joinstyle

**Remarks**

Values include:

- round (default)
- bevel
- miter

*VML Standard Attribute*

**Example**

The joints on the polyline are beveled.

```
   <v:polyline
   strokecolor="red" strokeweight="2pt"
   points="18pt,54pt,90pt,-9pt,180pt,63pt,261pt,27pt">
   <v:stroke joinstyle="bevel"/>
   </v:polyline>
```

---

## msdn online vml layout flow attribute
`msdn-online-vml-layout-flow-attribute.md`

					

					

Metin kutusundaki metin düzeninin akışını belirler. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="layout-flow: *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| yatay | Metin yatay olarak görüntülenir. Temerrüt. | 
| dikey | Metin dikey olarak görüntülenir. | 
| dikey-ideografik | İdeografik metin dikey olarak görüntülenir. | 
| yatay-ideografik | İdeografik metin yatay olarak görüntülenir. | 

VML Standart Özniteliği

              **Örnek**

Metin kutusundaki metin akışı dikey olarak akar.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <textbox string="VML text" layout-flow="vertical"/>
   </v:shape>
```

---

## msdn online vml left attribute
`msdn-online-vml-left-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines the position of the shape relative to the element left of it in the document flow. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="left: *expression* ">

**Script Syntax**

*element* .style.left="*expression*"

*expression*=*element*.style.left

**Remarks**

The **Left** attribute is similar to the standard HTML **Left** attribute for styles.

Units may be mapped to the parent element or may be in absolute units. This attribute will not be written out for shapes anchored inline.

Values include:

| Value | Description | 
|---|---|
| Auto | Default position of an element in the flow of the page. | 
| units | A number with an absolute units designator (cm, mm, in, pt, pc, or px) or a relative units designator (em or ex). If no units are given, pixels (px) is assumed. | 
| percentage | Value expressed as a percentage of the parent object's width. | 

*VML Standard Attribute*

**See Also**

**Example**

The left value of the shape is set to 1 in the example below.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
[Left Attribute Example](https://samples.msdn.microsoft.com/workshop/samples/vml/shape/examples/x_left.md). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml length attribute
`msdn-online-vml-length-attribute.md`

					

					

Açıklama balonunun uzunluğunu tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* length=" *ifadesi* ">

              **Açıklamalar**

Bu öznitelik, çok bölümlü belirtme çizgisi satırının ilk bölümünün uzunluğunu belirtir. Varsayılan değer 0'dır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lengthspecified attribute
`msdn-online-vml-lengthspecified-attribute.md`

					

					

Açıklama balonu için [Length](msdn-online-vml-length-attribute.html) özniteliğinin kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* lengthspecified=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir. True **Uzunluğu** özniteliği kullanılır. False bir "en uygun" denenir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lightface attribute
`msdn-online-vml-lightface-attribute.md`

					

					

Ekstrüzyonun ön yüzünün aydınlatmadaki değişikliklere yanıt verip vermeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* lightface=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .lightface="*ifadesi*"

              *ifade*=*öğesi*.lightface

              **Açıklamalar**

False , bir aydınlatma değeri değiştiğinde ön yüz yanıt vermez. Varsayılan değer True .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lightharsh attribute
`msdn-online-vml-lightharsh-attribute.md`

					

					

Birincil ışık kaynağının sert olup olmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* lightharsh=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .lightharsh="*ifadesi*"

.lightharsh* ifade=*öğesi

              **Açıklamalar**

False gölge sınırları fark edilir. Varsayılan değer True değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lightharsh2 attribute
`msdn-online-vml-lightharsh2-attribute.md`

					

					

İkincil ışık kaynağının sert olup olmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* lightharsh2=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .lightharsh2="*ifadesi*"

              *ifadesi*=*öğesi*.lightharsh2

              **Açıklamalar**

False , ikinci ışık kaynağı tarafından tanımlanan gölge sınırları fark edilir. Varsayılan değer True değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lightlevel attribute
`msdn-online-vml-lightlevel-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the intensity of the primary light source for the scene. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<o: *element* lightlevel=" *expression* ">

**Script Syntax**

*element* .lightlevel="*expression*"

*expression*=*element*.lightlevel

**Remarks**

The default value is 38,000.

*Microsoft Office Extensions Attribute*

---

## msdn online vml lightlevel2 attribute
`msdn-online-vml-lightlevel2-attribute.md`

					

					

Sahne için ikincil ışık kaynağının yoğunluğunu tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* lightlevel2=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .lightlevel2="*ifadesi*"

              *ifade*=*öğesi*.lightlevel2

              **Açıklamalar**

Varsayılan değer 38.000'dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml lightposition attribute
`msdn-online-vml-lightposition-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the position of the primary light in a scene. Read/write. **VgVector3D**..

**Applies To**

**Tag Syntax**

<o: *element* lightposition=" *expression* ">

**Script Syntax**

*element* .lightposition="*expression*"

*expression*=*element*.lightposition

**Remarks**

Use this value to move the light source for an extrusion. Different positions will lighten or darken each face of the extrusion. The default value is 50000,0,10000.

*Microsoft Office Extensions Attribute*

---

## msdn online vml lightposition2 attribute
`msdn-online-vml-lightposition2-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the position of the secondary light in a scene. Read/write. **VgVector3D**.

**Applies To**

**Tag Syntax**

<o: *element* lightposition2=" *expression* ">

**Script Syntax**

*element* .lightposition2="*expression*"

*expression*=*element*.lightposition2

**Remarks**

Use this value to move the second light source for an extrusion. Different positions will lighten or darken each face of the extrusion. The default value is -50000, 0, 10000.

*Microsoft Office Extensions Attribute*

---

## msdn online vml limo attribute
`msdn-online-vml-limo-attribute.md`

					

					

Yol üzerinde bir esnetme noktası tanımlar. Okuma/yazma. 
              **Vector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* limo=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .limo="*ifadesi*"

.limo* ifade=*öğesi

              **Açıklamalar**

Varsayılan değer "0 0"dır. Limuzin esnetmeler, bir şeklin grafik düzenleyicide kullanıcı tarafından nerede ve nasıl esnetilebileceğini tanımlayan şeklin kenarındaki noktalardır.

VML Standart Özniteliği

              **Örnek**

Bir limuzin esnetme noktası, yatay çizgi boyunca yarı yarıya tanımlanır.

```
   <v:line strokecolor="red"
   strokeweight="2pt" from="20pt,20pt" to="100pt,20pt">
   <v:path limo="60pt,20pt"/>
   </v:line>
```

---

## msdn online vml linestyle attribute
`msdn-online-vml-linestyle-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the line style of the stroke. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* linestyle=" *expression* ">

**Script Syntax**

*element* .linestyle="*expression*"

*expression*=*element*.linestyle

**Remarks**

Values include:

- Single (default)
- ThinThin
- ThinThick
- ThickThin
- ThickBetweenThin

*VML Standard Attribute*

**Example**

A double line is drawn with two thin strokes.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke linestyle="thinthin" />
   </v:line>
```

---

## msdn online vml lockrotationcenter attribute
`msdn-online-vml-lockrotationcenter-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the rotation of the extruded object is specified by the [RotationAngle](msdn-online-vml-rotationangle-attribute.html) attribute. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<o: *element* lockrotationcenter=" *expression* ">

**Script Syntax**

*element* .lockrotationcenter="*expression*"

*expression*=*element*.lockrotationcenter

**Remarks**

If **False**, the rotation is specified by the [Orientation](msdn-online-vml-orientation-attribute.html) attribute. The default is **True**.

Note that:

```
   <o:extrusion lockrotationcenter="false" orientationangle="45" orientation="(0,1,0)"/>
```
is the same as:

```
   <o:extrusion lockrotationcenter="true" rotationangle="45"/>
```
*Microsoft Office Extensions Attribute*

---

## msdn online vml map attribute
`msdn-online-vml-map-attribute.md`

					

					

Bir tanıtıcının eşleme aralığını tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* map=" *ifadesi* ">

              **Açıklamalar**

Tanıtıcının ifadeleri, **CoordSize** aralığından tanımlanan aralığa eşlenir. Varsayılan değer 0.1000'dir.

VML Standart Özniteliği

---

## msdn online vml margin bottom attribute
`msdn-online-vml-margin-bottom-attribute.md`

					

					

Şeklin yer işaretine göre dikdörtgen içeren alt kenarını belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* margin-bottom=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .marginbottom="*ifadesi*"

.marginbottom* ifade=*öğesi

              **Açıklamalar**

              **Margin-Bottom** özniteliği, stil sayfalarıyla kullanılan standart HTML **Margin-Bottom** özniteliğine benzer.

              **marginbottom** betik oluşturma için **margin-bottom** yerine kullanıldığını unutmayın. Ayrıca, **konumu** mutlak ise kenar boşluğunun değişmeyeceğini unutmayın.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Otomatik | Bir öğenin sayfanın akışındaki varsayılan konumu. | 
| birimler | Temerrüt. Mutlak birim belirleyicisi (cm, mm, in, pt, pc veya px) veya göreli birim belirleyicisi (em veya ex) olan bir sayı. Birim belirtilmemişse piksel (piksel) varsayılır. Varsayılan değer 0'dır. | 
| Yüzde | Üst nesnenin yüksekliğinin yüzdesi olarak ifade edilen değer. | 

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Alt kenar boşluğu 25 piksel olarak ayarlanır.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;margin-bottom:25px">
   </v:rect>
```
              [Margin-Bottom Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb229675(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml margin left attribute
`msdn-online-vml-margin-left-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the left edge of the shape's containing rectangle relative to the shape anchor. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="margin-left: *expression* ">

**Script Syntax**

*element* .style.marginleft="*expression*"

*expression*=*element*.style.marginleft

**Remarks**

The **Margin-Left** attribute is similar to the standard HTML **Margin-Left** attribute used with style sheets.

Note that **marginleft** is used instead of **margin-left** for scripting. Also note that if the **position** is **absolute**, the margin will not appear to change.

This property is used instead of **Left** for shapes in Microsoft Word and Microsoft Excel that are floating in a position relative to an anchor point.

Values include:

| Value | Description | 
|---|---|
| Auto | Default position of an element in the flow of the page. | 
| units | Default. A number with an absolute units designator (cm, mm, in, pt, pc, or px) or a relative units designator (em or ex). If no units are given, pixels (px) is assumed. The default value is 0. | 
| percentage | Value expressed as a percentage of the parent object's height. | 

*VML Standard Attribute*

**See Also**

**Example**

The left margin is set to 25 pixels.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;margin-left:25px">
   </v:rect>
```
[Margin-Left Attribute Example](https://learn.microsoft.com/en-us/previous-versions/visualstudio/design-tools/expression-studio-3/ee371308(v=expression.40)#examples). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml margin right attribute
`msdn-online-vml-margin-right-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the right edge of the shape's containing rectangle relative to the shape anchor. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="margin-right: *expression* ">

**Script Syntax**

*element* .style.marginright="*expression*"

*expression*=*element*.style.marginright

**Remarks**

The **Margin-Right** attribute is similar to the standard HTML **Margin-Right** attribute used with style sheets.

Note that **marginright** is used instead of **margin-right** for scripting. Also note that if the **position** is **absolute**, the margin will not appear to change.

Values include:

| Value | Description | 
|---|---|
| Auto | Default position of an element in the flow of the page. | 
| units | Default. A number with an absolute units designator (cm, mm, in, pt, pc, or px) or a relative units designator (em or ex). If no units are given, pixels (px) is assumed. The default value is 0. | 
| percentage | Value expressed as a percentage of the parent object's height. | 

*VML Standard Attribute*

**See Also**

**Example**

The right margin is set to 25 pixels.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;margin-right:25px">
   </v:rect>
```
[Margin-Right Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb229677(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml margin top attribute
`msdn-online-vml-margin-top-attribute.md`

					

					

Şeklin yer işaretine göre dikdörtgen içeren üst kenarını belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* margin-top=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .margin-top="*ifadesi*"

.margin-top* ifade=*öğesi

              **Açıklamalar**

              **Margin-Top** özniteliği, stil sayfalarıyla kullanılan standart HTML **Margin-Top** özniteliğine benzer.

Betik oluşturma için kenar boşluğu üst **yerine  margintop** kullanıldığını unutmayın. Ayrıca, 

**konumu**mutlak ise kenar boşluğunun değişmeyeceğini unutmayın.

Bu özellik, Microsoft Word ve Microsoft Excel'de yer işaretine göre bir konumda kayan şekiller için **Üst** yerine kullanılır.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Otomatik | Bir öğenin sayfanın akışındaki varsayılan konumu. | 
| birimler | Temerrüt. Mutlak birim belirleyicisi (cm, mm, in, pt, pc veya px) veya göreli birim belirleyicisi (em veya ex) olan bir sayı. Birim belirtilmemişse piksel (piksel) varsayılır. Varsayılan değer 0'dır. | 
| Yüzde | Üst nesnenin yüksekliğinin yüzdesi olarak ifade edilen değer. | 

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Üst kenar boşluğu 25 piksel olarak ayarlanır.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;margin-top:25px">
   </v:rect>
```
              [Margin-Top Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264087(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml master attribute
`msdn-online-vml-master-attribute.md`

					

					

              **ShapeType** öğesinin ana öğe olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:master=" *ifadesi* ">

              **Açıklamalar**

True **ShapeType** şekli işleme altyapısı tarafından işlenir. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

              **ShapeType** öğesi bir ana şekildir.

```
   <v:shapetype id="laure"
   coordorigin= "0 0" coordsize="200 200"
   fillcolor= "red" o:master="True"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shapetype>
```

---

## msdn online vml metal attribute
`msdn-online-vml-metal-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the surface of the extruded shape will resemble metal. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<o: *element* metal=" *expression* ">

**Script Syntax**

*element* .metal="*expression*"

*expression*=*element*.metal

**Remarks**

If set to **True**, this attribute causes the specularly reflected light to be the material color instead of the light source color, making the object seem more metallic.To further approximate a metallic material requires that specularity be relatively high (about 1.2) and diffusity be relatively low (about 0.6). The default value is **False**.

*Microsoft Office Extensions Attribute*

---

## msdn online vml method attribute
`msdn-online-vml-method-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the method used to generate a gradient fill. Read/write. **VgSigmaType**.

**Applies To**

**Tag Syntax**

<v: *element* method=" *expression* ">

**Script Syntax**

*element* .method="*expression*"

*expression*=*element*.method

**Remarks**

Values include:

| Value | Description | 
|---|---|
| None | No sigma fill. | 
| Linear | Linear sigma fill. | 
| Sigma | Sigma fill. Default. | 
| Any | Any sigma fill. | 

*VML Standard Attribute*

**Example**

The shape will have a red linear gradient fill.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:fill color="red" type="gradient" method="linear"/>
   </v:shape>
```

---

## msdn online vml minusx attribute
`msdn-online-vml-minusx-attribute.md`

					

					

Belirtme çizgisininx ekseni boyunca çevrilip çevrilmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* minusx=" *ifadesi* ">

              **Açıklamalar**

True , x ekseni boyunca bir açıklama balonu açılır. Varsayılan değer False değeridir. Açıklama balonları yeniden boyutlandırıldığında ve taşındığında, açıklama balonu bırakma ipucunun diğer tarafına çevrilir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml minusy attribute
`msdn-online-vml-minusy-attribute.md`

					

					

Belirtme çizgisinin eksenleri boyunca çevrilip çevrilmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* minusy=" *ifadesi* ">

              **Açıklamalar**

True , y ekseni boyunca bir açıklama balonu açılır. Varsayılan değer False değeridir. Açıklama balonları yeniden boyutlandırıldığında ve taşındığında, açıklama balonu bırakma ipucunun diğer tarafına çevrilir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml miterlimit attribute
`msdn-online-vml-miterlimit-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the smoothness of the miter joint. Read/write. **VgNumber**.

**Applies To**

**Tag Syntax**

<v: *element* miterlimit=" *expression* ">

**Script Syntax**

*element* .miterlimit="*expression*"

*expression*=*element*.miterlimit

**Remarks**

The maximum distance between the inner point and outer point of a joint. This number is a multiple of the thickness of the line.

The default value is 8.

*VML Standard Attribute*

**Example**

The joints on the polyline are mitered with a limit of 10, that is, 5 times 2 points.

```
   <v:polyline
   strokecolor="red" strokeweight="2pt"
   points="18pt,54pt,90pt,-9pt,180pt,63pt,261pt,27pt">
   <v:stroke miterlimit="5" joinstyle="miter"/>
   </v:polyline>
```

---

## msdn online vml movie attribute
`msdn-online-vml-movie-attribute.md`

					

					

Bir film görüntüsünün işaretçisini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:movie=" *ifadesi* ">

              **Açıklamalar**

Film verilerine yönelik bir işaretçi içeren macintosh veri bloğunu depolar.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso direction alt attribute
`msdn-online-vml-mso-direction-alt-attribute.md`

					

					

Metin kutularındaki metinler için alternatif yön tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-direction-alt: *ifadesi* ">

              **Açıklamalar**

              [Yön](msdn-online-vml-direction-attribute.html) özniteliğinin değeri **bağlam**olduğunda, **MSO-Direction-Alt** özniteliği kullanılır ve değeri de bağlam olur.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso fit shape to text attribute
`msdn-online-vml-mso-fit-shape-to-text-attribute.md`

					

					

Şeklin metin kutusuna sığacak şekilde uzatılıp uzatılmayacağını tanımlar. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-fit-shape-to-text: expression ">

              **Açıklamalar**

True , şekil metne sığacak şekilde uzatılır. Varsayılan değer False .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso fit text to shape attribute
`msdn-online-vml-mso-fit-text-to-shape-attribute.md`

					

					

Metnin şekle sığacak şekilde uzatılıp uzatılmayacağını tanımlar. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-fit-text-to-shape: *ifadesi* ">

              **Açıklamalar**

True metin şekle uyacak şekilde uzatılır. Varsayılan değer False .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso layout flow alt attribute
`msdn-online-vml-mso-layout-flow-alt-attribute.md`

					

					

Metin kutularındaki metinler için alternatif düzen akışını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-layout-flow-alt: *ifadesi* ">

              **Açıklamalar**

Bu öznitelik, düzen akışı ideografik olmayan diller için yukarıdan aşağıya doğru olduğunda [Layout-Flow](msdn-online-vml-layout-flow-attribute.html) özniteliği yerine kullanılır. Bu öznitelik kullanıldığında, değer alttan üste .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso next textbox attribute
`msdn-online-vml-mso-next-textbox-attribute.md`

					

					

Serideki sonraki metin kutusunun kimliği. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-next-textbox: *ifade* ">

              **Açıklamalar**

Bağlantılı metin kutuları kümesini izlemek için bunu kullanın.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso position horizontal attribute
`msdn-online-vml-mso-position-horizontal-attribute.md`

					

					

Microsoft Word'deki nesneler için yatay konumlandırma verilerini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* mso-position-horizontal=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- mutlak
- Sol
- orta
- Sağ
- içinde
- dışarı

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso position horizontal relative attribute
`msdn-online-vml-mso-position-horizontal-relative-attribute.md`

					

					

Microsoft Word'deki nesneler için göreli yatay konum verilerini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:mso-position-horizontal-relative=" *ifadesi* ">

              **Açıklamalar**

MSO-Position-Horizontal [değiştirmek için kullanılır. Değerler şunlardır:](msdn-online-vml-mso-position-horizontal-attribute.html)

- Kenar boşluğu
- sayfa
- Metin
- Char

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso position vertical attribute
`msdn-online-vml-mso-position-vertical-attribute.md`

					

					

Microsoft Word'deki nesneler için dikey konum verilerini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* mso-position-vertical=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- mutlak
- Sayfanın Üstü
- orta
- dip
- içinde
- dışarı

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso position vertical relative attribute
`msdn-online-vml-mso-position-vertical-relative-attribute.md`

					

					

Microsoft Word'deki nesneler için göreli dikey konum verilerini belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:mso-position-vertical-relative=" *ifadesi* ">

              **Açıklamalar**

MSO-Position-Vertical [değiştirmek için kullanılır. Değerler şunlardır:](msdn-online-vml-mso-position-vertical-attribute.html)

- Kenar boşluğu
- sayfa
- Metin
- satır

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso rotate attribute
`msdn-online-vml-mso-rotate-attribute.md`

					

					

Metin kutusundaki metin için belirli bir döndürme değeri tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-rotate: *ifade* ">

              **Açıklamalar**

Değerler (derece olarak) şunları içerir:

- 0 (varsayılan)
- 90
- 180
- -90

Bu öznitelik, Microsoft Office tarafından Web belgelerinde veri depolamak için kullanılır, ancak Microsoft Internet Explorer 5 veya daha büyük bir dosyada işlenmez.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso text scale attribute
`msdn-online-vml-mso-text-scale-attribute.md`

					

					

Metni şekillere sığdırmak için ölçeklendirme faktörünü tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-text-scale: *ifade* ">

              **Açıklamalar**

Bu özniteliği yalnızca **MSO-Fit-Text-To-Shape****True**olarak ayarlanmışsa kullanabilirsiniz. Varsayılan değer 0'dır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso text shadow attribute
`msdn-online-vml-mso-text-shadow-attribute.md`

					

					

Metin yolundaki metne gölge uygulanıp uygulanmadığını tanımlar. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-text-shadow: *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml mso wrap distance bottom attribute
`msdn-online-vml-mso-wrap-distance-bottom-attribute.md`

					

					

Şeklin alt tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-distance-bottom: *ifadesi* ">

              **Açıklamalar**

Bu özniteliğin CSS **Margin** özniteliğinden farklı olduğunu unutmayın. 
              **Kenar Boşluğu** şeklin başlangıcını kenar boşluğu alanlarını içerecek şekilde değiştirir, ancak Microsoft Office'teki kaydırma uzaklığı şeklin kaynağını değiştirmez.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin alt kaydırma mesafesi 10 noktadır.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-bottom:10pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml mso wrap distance left attribute
`msdn-online-vml-mso-wrap-distance-left-attribute.md`

					

					

Şeklin sol tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-distance-left: *ifadesi* ">

              **Açıklamalar**

Bu özniteliğin CSS **Margin** özniteliğinden farklı olduğunu unutmayın. 
              **Kenar Boşluğu** şeklin başlangıcını kenar boşluğu alanlarını içerecek şekilde değiştirir, ancak Microsoft Office'teki kaydırma uzaklığı şeklin kaynağını değiştirmez.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin sola kaydırma uzaklığı 10 noktadır.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-left:10pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml mso wrap distance right attribute
`msdn-online-vml-mso-wrap-distance-right-attribute.md`

					

					

Şeklin sağ tarafından çevresinde kaydıran metne olan uzaklığı tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-distance-right: *ifade* ">

              **Açıklamalar**

Bu özniteliğin CSS **Margin** özniteliğinden farklı olduğunu unutmayın. 
              **Kenar Boşluğu** şeklin başlangıcını kenar boşluğu alanlarını içerecek şekilde değiştirir, ancak Microsoft Office'teki kaydırma uzaklığı şeklin kaynağını değiştirmez.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin 10 nokta sağa kaydırma uzaklığı vardır.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-right:10pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml mso wrap distance top attribute
`msdn-online-vml-mso-wrap-distance-top-attribute.md`

					

					

Şeklin üst kısmından çevresinde kaydıran metne olan uzaklığı tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-distance-top: *ifade* ">

              **Açıklamalar**

Bu özniteliğin CSS **Margin** özniteliğinden farklı olduğunu unutmayın. 
              **Kenar Boşluğu** şeklin başlangıcını kenar boşluğu alanlarını içerecek şekilde değiştirir, ancak Microsoft Office'teki kaydırma uzaklığı şeklin kaynağını değiştirmez.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin üst kaydırma uzaklığı 10 noktadır.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-top:10pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml mso wrap edited attribute
`msdn-online-vml-mso-wrap-edited-attribute.md`

					

					

Sarmalama koordinatlarının kullanıcı tarafından özelleştirilip özelleştirildiğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-edited: *ifadesi* ">

              **Açıklamalar**

Kaydırma koordinatları bir düzenleyici tarafından oluşturulursa, bu öznitelik True olur; aksi takdirde bir kullanıcı tarafından özelleştirilir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin kaydırma koordinatları bir şekil düzenleyicisi tarafından oluşturulmuştur.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-edited:True"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml mso wrap mode attribute
`msdn-online-vml-mso-wrap-mode-attribute.md`

					

					

Metin için kaydırma modunu tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="mso-wrap-mode: *ifade* ">

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| kare | Metni bir kare içinde şeklin çevresinde kaydırılır. | 
| sıkı | Metin şeklin yakınlarına kaydırılır. | 
| üst ve alt | Metin yukarıdan aşağıya atlar. | 
| içinden | Metin şeklin içinden görüntülenir. | 
| hiç kimse | Metin kaydırılmıyor. | 

Microsoft PowerPoint tarafından, Otomatik Şekil içindeki sözcük kaydırmanın açık (**kare**) veya kapalı (**yok**) olduğunu belirtmek üzere HTML'ye kaydetmek için kullanılır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Aşağıdaki kod, PowerPoint'te Otomatik Şekil içindeki wordwrap özelliğinin açık olduğunu gösterir.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-mode:square"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```

---

## msdn online vml obscured attribute
`msdn-online-vml-obscured-attribute.md`

					

					

Gölgenin saydam olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* obscured=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .obscured="*ifadesi*"

              *ifadesi*=*öğesi*.obscured

              **Açıklamalar**

True , şeklin üzerinde dolgu yoksa gölgeyi görmenizi sağlar. Varsayılan değer False .

VML Standart Özniteliği

              **Örnek**

Arka plan gölgede gösterilir.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m1,1 l 1,200,200,200, 200,1 x e">
   <v:shadow on="True" obscured="True"/>
   </v:shape>
```

---

## msdn online vml offset2 attribute
`msdn-online-vml-offset2-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines a second offset. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<v: *element* offset2=" *expression* ">

**Script Syntax**

*element* .offset2="*expression*"

*expression*=*element*.offset2

**Remarks**

The default for a second offset for the x value is 0 and the default for the y value is 0. Values are either an absolute measurement, or a fractional value of shape. If fractional, the values range from 50% to -50%.

Use a second offset to create special shadow effects. See the [Type](type-attribute--shadow--vml.html) attribute for more information about second offsets.

*VML Standard Attribute*

**Example**

A double shadow is created for the shape.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:shadow on="True" color="red" color2="blue"
   offset="50%" offset2="-20%" type="double"/>
   </v:shape>
```

---

## msdn online vml oleicon attribute
`msdn-online-vml-oleicon-attribute.md`

					

					

Bir OLE nesnesinin simge olarak görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:oleicon=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False . True OLE nesnesi simge olarak görüntülenir.

Bu öznitelik Microsoft Office tarafından kullanılır, ancak Microsoft Internet Explorer tarafından kullanılmaz.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml oleid attribute
`msdn-online-vml-oleid-attribute.md`

					

					

Görüntünün OLE kimliğini depolar. Okuma/yazma. VgNumber .

              *
              * için geçerlidir

etiket sözdizimi

              <v: **öğesi** o:oleid=" **ifadesi** ">

              *Açıklamalar*

OLE Kimliği değerleri için ayrılmıştır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml oned attribute
`msdn-online-vml-oned-attribute.md`

					

					

Şeklin ek tutamaçlarının gizlenip gizlenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:oned=" *ifadesi* ">

              **Açıklamalar**

Sol üst ve sağ alt hariç tüm şekil tutamaçlarını gizler; diğer bir ifadeyle, düz çizgi segmenti için kullanılan tutamaçların aynısı. Varsayılan değer False ' dir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin sol üst ve sağ alt tutamaçları dışında tümü gizlenir.

```
   <v:shape id="rect01" OnEd="True"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-top:10pt"
   path="m 5,5 l 5,195, 195,195, 195,5 x e">
   </v:shape>
```

---

## msdn online vml onmouseover attribute
`msdn-online-vml-onmouseover-attribute.md`

					

					

Şekil için fare olayını tetikler. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* onmouseover=" *ifadesi* ">

              **Açıklamalar**

Fare işaretçisi şeklin üzerindeyken bir "mouseover" olayı oluşturulur. Değer, bu anahtar sözcüğü (nesneye başvuru olarak) ve ardından nesne modeli söz dizimi kullanılarak oluşturulur. Örneğin, dolgu rengini kırmızı olarak değiştirmek için aşağıdakileri kullanın:

onmouseover="this.fillcolor='red'"

İfadeyi kapatmak için tek ve çift tırnak işaretlerinin kullanıldığına dikkat edin.

VML Standart Özniteliği

              **Örnek**

Fare işaretçisi şeklin üzerindeyken dolgu rengi kırmızıdan yeşile döner.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20"
   onmouseover='this.fillcolor="green"'>
   </v:rect>
```
              [OnMouseOver Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264088(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml opacity2 attribute
`msdn-online-vml-opacity2-attribute.md`

					

					

İkinci dolgu renginin saydamlığını tanımlar. Okuma/yazma. 
              [VgFraction](msdn-online-vml-vgfraction-data-type.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:opacity2=" *ifadesi* ">

              **Açıklamalar**

Dolgunun arka plan renginin saydamlığını tanımlamak için kullanılır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml orientation attribute
`msdn-online-vml-orientation-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the vector around which a shape can be rotated. Read/write. **VgVector3D**.

**Applies To**

**Tag Syntax**

<o: *element* orientation=" *expression* ">

**Script Syntax**

*element* .orientation="*expression*"

*expression*=*element*.orientation

**Remarks**

Use the [OrientationAngle](msdn-online-vml-orientationangle-attribute.html) attribute to specify the amount of rotation around this vector. Default value is 100,0,0.

*Microsoft Office Extensions Attribute*

---

## msdn online vml orientationangle attribute
`msdn-online-vml-orientationangle-attribute.md`

					

					

Bir ekstrüzyonun yönlendirme etrafında döndürdüğünü açıyı tanımlar. Okuma/yazma. VgAngle .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* orientationangle=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .orientationangle="*ifadesi*"

.orientationangle* ifade=*öğesi

              **Açıklamalar**

              [Yönlendirme](msdn-online-vml-orientation-attribute.html), ekstrüde edilmiş bir şeklin etrafında döndüğü vektördür. Varsayılan değer 0 derecedir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml path attribute
`msdn-online-vml-path-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the line that makes up the edges of a shape. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* path=" *expression* ">

**Script Syntax**

*element* .path="*expression*"

*expression*=*element*.path

**Remarks**

If a shape contains the [Path](msdn-online-vml-path-element.html) element, the path commands of the Path element take precedence over the shape attribute value. See the **Path** element topic for details on the command set used for paths.

*VML Standard Attribute*

**Example**

A closed square path is defined in the string of the path attribute. An initial point is defined with `m` (used for the **moveto** command) at 1,1 and a line is drawn with `l` (the letter "L" used for the command **lineto**) from the starting position (1,1) to the other three points (in order): 1,200; 200,200; 200,1. The line is closed with `x` (**close**) and ended with `e` (**end**). Note that coordinates are given in the relative coordinate space and that the real size is determined by the **width** and **height**.

```
   <v:shape id="rect01"
   fillcolor="red" strokecolor="red"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1;width:20;height:20"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
[Path Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264089(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml plane attribute
`msdn-online-vml-plane-attribute.md`

					

					

Ekstrüzyona doğru açılarda olan düzlemi belirtir. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* plane=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .plane="*ifadesi*"

              *ifade*=*öğesi*.plane

              **Açıklamalar**

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| xy | Ekstrüzyon xy düzlemine doğru açılardadır. Temerrüt | 
| zx | Ekstrüzyon zx düzlemine doğru açılardadır. | 
| yz | Ekstrüzyon yz düzlemine doğru açılarda. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml points attribute
`msdn-online-vml-points-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a set of points that make up a polyline. Read/write. [IVgPoints](msdn-online-vml-ivgpoints-data-type.html) .

**Applies To**

**Tag Syntax**

<v: *element* points=" *expression* ">

**Script Syntax**

*element* .points="*expression***"**

*expression*=*element*.points

**Remarks**

Defines a set of straight line segments that are composed of a series of points. If the parent is not a VML element, the default [unit](msdn-online-vml-units.html) is a pixel (but in, cm, mm, pt, pc may also be specified). The default value is "0,0 10,10". Note that commas are not required, but they make for easier readability.

*VML Standard Attribute*

**Example**

The polyline starts at the point 10,10 and ends at 100,100, with the valuesin points.

```
   <v:polyline id="mypolyline"
   points="10pt,10pt 100pt,100pt">
   </v:polyline>
```

---

## msdn online vml polar attribute
`msdn-online-vml-polar-attribute.md`

					

					

Kutup tutamaçlarının orta konumunu belirtir. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* polar=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer null dizedir. Değerler belirtilirse bu, ölçümün kutupsal olduğunu ve [Position](position-attribute--h--vml.html) özniteliğinin x ve y değerleri yerine tanıtıcının yarıçap ve açı değerlerini tanımladığını gösterir.

VML Standart Özniteliği

---

## msdn online vml preferrelative attribute
`msdn-online-vml-preferrelative-attribute.md`

					

					

Nesnenin özgün boyutunun yeniden biçimlendirildikten sonra kaydedilip kaydedilmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:preferrelative=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False ' dir. True , nesnenin özgün boyutu depolanır ve tüm yeniden boyutlandırma bu özgün boyutun yüzdesini temel alır. Aksi takdirde, her yeniden boyutlandırma ölçeğini%100'e sıfırlar.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil yeniden boyutlandırılırsa, özgün boyut depolanmaz.

```
   <v:rect id=myrect fillcolor="red" preferrelative="False"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml print attribute
`msdn-online-vml-print-attribute.md`

					

					

Şeklin yazdırılıp yazdırılmayacağını belirler. Okuma/yazma. VgTriState [.](msdn-online-vml-vgtristate.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* print=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .print="*ifadesi*"

.print* ifade=*öğesi

              **Açıklamalar**

Şekillerin yazdırılıp yazdırılmayacağını belirtmenin bir yolu olarak sağlanır. Bir şeklin, bu özniteliğin False sonucu yazdırılmasa bile ekranda görüntülenebileceğini unutmayın. Varsayılan değer True değeridir.

Bu öznitelik Microsoft Office tarafından kullanılır, ancak Microsoft Internet Explorer tarafından kullanılmaz.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml radiusrange attribute
`msdn-online-vml-radiusrange-attribute.md`

					

					

Kutup tutamacının aralığını tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: radiusrange="  öğesi *ifadesi* ">

              **Açıklamalar**

Radyal tanıtıcı için en düşük ve en yüksek değer tanımlanır. Her değer bir sabit veya formül olabilir. Bir değer tanımlanmamışsa tutamaç radyal yönde sınır olmadan taşınabilir. Bu öznitelik yalnızca kutup ayarlama tutamaçları için geçerlidir. Varsayılan değer 0,0'dır.

VML Standart Özniteliği

---

## msdn online vml regroupid attribute
`msdn-online-vml-regroupid-attribute.md`

					

					

Şekil için önceki bir grubu tanımlar. Okuma/yazma. VgInteger .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:regroupid=" *ifadesi* ">

              **Açıklamalar**

Kimlik numarası, artık gruplanmamış şekil gruplarını tanımlamak için kullanılır. Şekillerin program aracılığıyla yeniden gruplandırılmasına izin verir.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil, 040754 grup kimliğiyle belirtilen bir grubun parçasıydı.

```
   <v:shape id="rect01" ReGroupID="040754"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-top:10pt"
   path="m 5,5 l 5,195, 195,195, 195,5 x e">
   </v:shape>
```

---

## msdn online vml relativeposition attribute
`msdn-online-vml-relativeposition-attribute.md`

					

					

Nesne için göreli bir konum tanımlar. Okuma/yazma. 
              [IVgVector2D](msdn-online-vml-ivgvector2d-data-type.html).

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:relativeposition=" *ifadesi* ">

              **Açıklamalar**

Microsoft Word'de nesneleri konumlandırmak için kullanılır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml render attribute
`msdn-online-vml-render-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the rendering mode of the extrusion. Read/write. **String**.

**Applies To**

**Tag Syntax**

<o: *element* render=" *expression* ">

**Script Syntax**

*element* .render="*expression*"

*expression*=*element*.render

**Remarks**

Values include:

| Value | Description | 
|---|---|
| solid | Rendering displays a solid shape. Default. | 
| wireframe | Rendering displays a wireframe shape. | 
| boundingcube | Rendering displays the bounding cube that contains the shape. | 

*Microsoft Office Extensions Attribute*

---

## msdn online vml rotationangle attribute
`msdn-online-vml-rotationangle-attribute.md`

					

					

Nesnenin x ve y eksenleri hakkındaki döndürmesini belirtir. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* rotationangle=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .rotationangle="*ifadesi*"

              *ifadesi*=*öğesi*.rotationangle

              **Açıklamalar**

Nesnenin döndürmesi, y ekseniyle ilgili bir döndürme açısı ve ardından x ekseniyle ilgili döndürme açısı ile tanımlanır. Z ekseni açısı, şeklin standart HTML Stili **Döndürme** özniteliğinin değeriyle denetlenır. Varsayılan değer 0,0'dır.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml rotationcenter attribute
`msdn-online-vml-rotationcenter-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Specifies the center of rotation for a shape. Read/write. **Vector3D**.

**Applies To**

**Tag Syntax**

<o: *element* rotationcenter=" *expression* ">

**Script Syntax**

*element* .rotationcenter="*expression*"

*expression*=*element*.rotationcenter

**Remarks**

Defines the offset of the rotation in terms of fractions of the shape's size. The default value is 0,0,0.

*Microsoft Office Extensions Attribute*

---

## msdn online vml ruleinitiator attribute
`msdn-online-vml-ruleinitiator-attribute.md`

					

					

Bir kural altyapısının kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:ruleinitiator=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir. Değer True ise bir kural altyapısı kullanılır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekil bir kural altyapısı tarafından işlenir.

```
   <v:rect id=myrect fillcolor="red" rulesinitiator="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml ruleproxy attribute
`msdn-online-vml-ruleproxy-attribute.md`

					

					

Kural altyapısı için bir ara sunucu kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* ruleproxy=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False değeridir. True bir ara sunucu kullanılır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekli işlemek için bir ara sunucu kullanılır.

```
   <v:rect id=myrect fillcolor="red" ruleproxy="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml selection attribute
`msdn-online-vml-selection-attribute.md`

					

					

Şeklin düzenleyicide seçilebilir olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* selection=" *ifadesi* ">

              **Açıklamalar**

True şeklin seçimi kaldırılır. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml shadowok attribute
`msdn-online-vml-shadowok-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether a shadow will be displayed. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* shadowok=" *expression* ">

**Script Syntax**

*element* .shadowok="*expression*"

*expression*=*element*.shadowok

**Remarks**

If **False**, the path cannot have a shadow. The default is **True**. This attribute overrides all other shadow attributes in the parent or **Shadow** element.

*VML Standard Attribute*

**Example**

The shape will not have a shadow.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="green"
   style="top:1;left:1;width:50;height:50">
   <v:shadow on="True" offset="5pt,5pt" color="blue"/>
   <v:path id= "myPath" shadowok="False" v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```

---

## msdn online vml shapetype attribute
`msdn-online-vml-shapetype-attribute.md`

					

					

Otomatik Şekil türünün bir düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* shapetype=" *ifadesi* ">

              **Açıklamalar**

True , otomatik şeklin türü grafik düzenleyicide değiştirilemez. Varsayılan değer False ' dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml shininess attribute
`msdn-online-vml-shininess-attribute.md`

					

					

Ekstrüzyon yüzeyinde yansıtılan ışığın konsantrasyonunu tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* shininess=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .shininess="*ifadesi*"

              *ifade*=*öğesi*.shininess

              **Açıklamalar**

Yüksek değerler (8-10) bir aynanın parlaklığını ve düşük değerlerin (2-3) yaklaşık olarak benekli bir etkiye sahip olmasını sağlar. 4-7 değerleri tipiktir. Yansımalar diğer nesneleri yansıtmaz; yalnızca noktalı ışık kaynakları yansıtılır. Varsayılan değer 5'tir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml singleclick attribute
`msdn-online-vml-singleclick-attribute.md`

					

					

Tek tıklamayla metnin seçilebilir olup olmadığını tanımlar. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="singleclick: *ifadesi* ">

              **Açıklamalar**

True tek bir tıklamayla metin seçilebilir. Varsayılan değer False ' dir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml skewamt attribute
`msdn-online-vml-skewamt-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of skew of an extrusion. Read/write. **VgPercent**.

**Applies To**

**Tag Syntax**

<o: *element* skewamt=" *expression* ">

**Script Syntax**

*element* .skewamt="*expression*"

*expression*=*element*.skewamt

**Remarks**

Applies to an extrusion only if the extrusion [Type](type-attribute--extrusion--vml.html) attribute value is *parallel*. Default value is 50%.

*Microsoft Office Extensions Attribute*

---

## msdn online vml skewangle attribute
`msdn-online-vml-skewangle-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the amount of skew of an extrusion. Read/write. **VgAngle**.

**Applies To**

**Tag Syntax**

<o: *element* skewangle=" *expression* ">

**Script Syntax**

*element* .skewangle="*expression*"

*expression*=*element*.skewangle

**Remarks**

Applies to an extrusion only if the extrusion [Type](type-attribute--extrusion--vml.html) attribute value is *parallel*. Default value is 45 degrees.

*Microsoft Office Extensions Attribute*

---

## msdn online vml specularity attribute
`msdn-online-vml-specularity-attribute.md`

					

					

Ekstrüde edilmiş şeklin belirtimini tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* specularity=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .specularity="*ifadesi*"

              *ifade*=*öğesi*.specularity

              **Açıklamalar**

Bu değer, olay ışığının yansıtılmış ışığa oranını tanımlar. Normal değerler 0 ile 1 arasında değişir. Varsayılan değer 0'dır.

1'den büyük değerler belirtilirse olağan dışı etkiler oluşabilir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml spt attribute
`msdn-online-vml-spt-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines a number used internally by Microsoft Office to identify types of shapes. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* o:spt=" *expression* ">

Script Syntax

*element* .spt="*expression*"

*expression*=*element*.spt

**Remarks**

Reserved for internal use only.

Microsoft Office Extensions Attribute

---

## msdn online vml startangle attribute
`msdn-online-vml-startangle-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the starting point of the arc. Read/write. [VgAngleInDegrees](msdn-online-vml-vgangleindegrees-data-type.html) .

**Applies To**

**Tag Syntax**

<v: *element* endangle=" *expression* ">

**Script Syntax**

*element* .endAngle="*expression*"

*expression*=*element*.endAngle

**Remarks**

The arc is defined as a stroke drawn along an oval bounded by the **Style** attributes of a shape. The start of the stroke is defined by an angle measured from straight up (12 o'clock) clockwise. The default value is 0 degrees.

VML Standard Attribute

**Example**

The arc is smiling. The start point is at the 90-degree point of an oval inscribed inside the shape bounding box. The end point is at the 270-degree point of the oval.

```
   <v:arc id="myarc"
   style="position:relative;top:10;left:10;width:200;height:200"
   startangle="90" endangle="270">
   </v:arc>
```

---

## msdn online vml startarrow attribute
`msdn-online-vml-startarrow-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the arrowhead for the start of a line. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* startarrow=" *expression* ">

**Script Syntax**

*element* .startarrow="*expression*"

*expression*=*element*.startarrow

**Remarks**

Values include:

- None (default)
- Block
- Classic
- Diamond
- Oval
- Open

VML Standard Attribute

**Example**

A line is drawn with a classic arrowhead on the start of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke StartArrow="classic"/>
   </v:line>
```

---

## msdn online vml startarrowlength attribute
`msdn-online-vml-startarrowlength-attribute.md`

					

					

Bir çizginin başlangıcı için ok ucu uzunluğunu tanımlar. Okuma/yazma. 
              **VgArrowheadLength**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* startarrowlength=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .startarrowlength="*ifadesi*"

              *ifade*=*öğesi*.startarrowlength

              **Açıklamalar**

Değerler şunlardır:

- Kısa
- Orta (varsayılan)
- Uzun

VML Standart Özniteliği

              **Örnek**

Vuruşun başında kısa bir klasik ok ucuyla bir çizgi çizilir.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke startarrow="classic" startarrowlength="short"/>
   </v:line>
```

---

## msdn online vml startarrowwidth attribute
`msdn-online-vml-startarrowwidth-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the arrowhead width for the start of a line. Read/write. **VgArrowheadWidth**.

**Applies To**

**Tag Syntax**

<v: *element* startarrowwidth=" *expression* ">

**Script Syntax**

*element* .startarrowwidth="*expression*"

*expression*=*element*.startarrowwidth

**Remarks**

Values include:

- Narrow
- Medium (default)
- Wide

VML Standard Attribute

**Example**

A line is drawn with a wide classic arrowhead on the start of the stroke.

```
   <v:line strokecolor="red"
   strokeweight="2pt" to="100pt,20pt" from="20pt,20pt">
   <v:stroke startarrow="classic" startarrowwidth="wide"/>
   </v:line>
```

---

## msdn online vml string attribute
`msdn-online-vml-string-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the text of the text path. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* string=" *expression* ">

**Script Syntax**

*element* .string="*expression*"

*expression*=*element*.string

**Remarks**

You must assign a text string to display text on a text path.

VML Standard Attribute

**Example**

The string that will be displayed is "VML Text".

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml strokecolor attribute
`msdn-online-vml-strokecolor-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the brush color that strokes the path of a shape. Read/write. [IVgColor](msdn-online-vml-ivgcolor.html).

**Applies To**

**Tag Syntax**

<v: *element* strokecolor=" *expression* ">

**Script Syntax**

*element* .strokecolor="*expression*"

*expression*=*element*.strokecolor

**Remarks**

The value is duplicated from the **Color** attribute of the [Stroke](msdn-online-vml-stroke-element.html) element.

*VML Standard Attribute*

**Example**

The color of the stroke of the rectangle is red.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="white"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1;width:20;height:20"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
[StrokeColor Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264093(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml stroked attribute
`msdn-online-vml-stroked-attribute.md`

					

					

Yola vuruş yapılıp yapılmayacağını tanımlar. Okuma/yazma. VgTriState [.](msdn-online-vml-vgtristate.html)

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* stroked=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .stroked="*ifadesi*"

              *ifade*=*öğesi*.stroked

              **Açıklamalar**

Değer, [Stroke](msdn-online-vml-stroke-element.html) öğesinin **On** özniteliğinden yineleniyor.

VML Standart Özniteliği

              **Örnek**

Şekil yolu konturludur.

```
   <v:shape id="rect01" stroked="True"
   strokecolor="red" fillcolor="white"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1;width:20;height:20"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
              [Konturlu Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264094(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml strokeok attribute
`msdn-online-vml-strokeok-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether a stroke will be displayed. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* strokeok=" *expression* ">

**Script Syntax**

*element* .strokeok="*expression*"

*expression*=*element*.strokeok

**Remarks**

If **False**, the path cannot be stroked. The default is **True**. This attribute overrides all other stroke attributes in the parent or **Stroke** element.

*VML Standard Attribute*

**Example**

The path will not be stroked.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50">
   <v:path id="myPath" strokeok="False" v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```

---

## msdn online vml strokeweight attribute
`msdn-online-vml-strokeweight-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the brush thickness that strokes the path of a shape. Read/write. **VGLength**.

**Applies To**

**Tag Syntax**

<v: *element* strokeweight=" *expression* ">

**Script Syntax**

*element* .strokeweight="*expression*"

*expression*=*element*.strokeweight

**Remarks**

The value is duplicated from the **Weight** attribute of the **Stroke** element. If a number is specified, but no units are added, the default unit of measurement is the Emu. If no value is specified, the default is 1 pixel (1px).

For scripting, however, the default unit of measurement is in points.

*VML Standard Attribute*

**See Also**

**Example**

The stroke weight of the shape is 1 point.

```
   <v:shape id="rect01" strokeweight="1pt"
   strokecolor="red" fillcolor="white"
   coordorigin="0 0" coordsize="200 200"
   style="position:relative;top:1;left:1;width:20;height:20"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   </v:shape>
```
[StrokeWeight Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264095(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml style attribute
`msdn-online-vml-style-attribute.md`

					

					

Çerçevenin stilini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style="*ifadesi*"

              *ifade*=*öğesi*.style

              **Açıklamalar**

Bu öznitelik, konumlandırma için normal CSS stili özniteliklerini kullanır.

VML Standart Özniteliği

              **Örnek**

Stil, çerçevenin gerçek konumunu tanımlar.

```
   <v:vmlframe id="frame01" clip="True"
   origin="100pt,100pt" size="50pt,50pt"
   src="external.vml#shape01"
   style='top:160pt; left:100pt; width:50pt; height:50pt'>
   </v:vmlframe>
```

---

## msdn online vml switch attribute
`msdn-online-vml-switch-attribute.md`

					

					

Tanıtıcı yönlerinin değiştirilip değiştirilmediğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* switch=" *ifadesi* ">

              **Açıklamalar**

True , şekil genişten uzunsa tutamaç x ve y yönleri arasında değiştirilir. Varsayılan değer False değeridir.

Bu öznitelik, limuzin esnetme davranışına sahip şekiller için kullanılır.

VML Standart Özniteliği

---

## msdn online vml tablelimits attribute
`msdn-online-vml-tablelimits-attribute.md`

					

					

Tablodaki her satır için en düşük yükseklik değerlerinin listesi. Okuma/yazma. 
              **VgLengthArray**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:tablelimits=" *ifadesi* ">

              **Açıklamalar**

Yerel tablolar için Microsoft PowerPoint tarafından kullanılır. Varsayılan değer null .

Değer bir şekilde depolanmış olsa da, özniteliği yalnızca tablo gruplandırılmış şekillerden oluşuyorsa yararlıdır. Tablo hücrelerine metin eklendiğinde satır yüksekliği artabilir. 
              **TableLimits** özniteliği özgün satır yüksekliğini depolar, böylece metin silinirse satır yüksekliği özgün değerin altına düşmez.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml tableproperties attribute
`msdn-online-vml-tableproperties-attribute.md`

					

					

Tablo özelliklerini belirler. Okuma/yazma. tamsayı .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:tableproperties=" *ifadesi* ">

              **Açıklamalar**

Yerel tablolar için Microsoft PowerPoint tarafından kullanılır. Varsayılan değer 0'dır. Bu tamsayının yalnızca ilk üç biti kullanılır.

Değer bir şekilde depolanmış olsa da, özniteliği yalnızca tablo gruplandırılmış şekillerden oluşuyorsa yararlıdır. Bitler birleştirilebilir.

Aşağıdaki bit değerleri eklenir.

| Bit | Açıklama | 
|---|---|
| 1 | Şekil grubunun bir tablo olup olmadığını ayarlayın. | 
| 2 | Şeklin yer tutucu olup olmadığını ayarlayın. | 
| 3 | Tablo metninin çift yönlü olup olmadığını ayarlayın. | 

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml target attribute
`msdn-online-vml-target-attribute.md`

					

					

URL'nin görüntülendiği çerçeveyi veya pencereyi tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* target=" *ifadesi* ">

              **Açıklamalar**

              **Target** özniteliği, tutturucuların standart HTML **Target** özniteliğine benzer.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| TargetName | Belgenin yüklendiği çerçevenin veya pencerenin adını içeren dize. | 
| _boş | Bağlı belgenin yeni bir boş pencereye yüklendiğini belirtir. Bu pencere adlandırılmaz. | 
| _medya | Windows XP Service Pack 2 için Internet Explorer 6'da _media özniteliği kullanımdan kaldırılmış ve artık desteklenmemektedir. İlk olarak Internet Explorer 6'da kullanılabilir olan bu değer, bağlı belgenin Medya Çubuğu'na yüklenmesi gerektiğini belirtti. | 
| _ebeveyn | Bağlı belgenin, bağlantıyı içeren belgenin hemen üst öğesine yüklendiğini belirtir. | 
| _aramak | Windows XP Service Pack 2 için Internet Explorer 7 itibarıyla: _search özniteliği eskidir ve artık desteklenmemektedir. İlk olarak Internet Explorer 6'da sağlanan bu değer, bağlı belgenin tarayıcının arama bölmesine yüklendiğini belirtti. | 
| _kendi | Bağlantılı belgenin, bağlantının tıklandığı pencereye (etkin pencere) yüklendiğini belirtir. | 
| _Sayfanın Üstü | Bağlı belgenin en üstteki pencereye yüklendiğini belirtir. | 

VML Standart Özniteliği

              **Örnek**

Dikdörtgen tıklandığında, tarayıcı Microsoft Corporation giriş sayfasını aynı pencereye yükler.

```
   <v:rect id=myrect fillcolor="red"
   href="https://www.microsoft.com" target="_self"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```
              [Hedef Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264096(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml text attribute
`msdn-online-vml-text-attribute.md`

					

					

Şekle eklenen metnin düzenlenip düzenlenemeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* text=" *ifadesi* ">

              **Açıklamalar**

True , şekle eklenen metin grafik düzenleyici tarafından değiştirilemez. Varsayılan değer False değeridir.

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml text decoration attribute
`msdn-online-vml-text-decoration-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the style of text decoration. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="text-decoration: *expression* ">

**Script Syntax**

*element* .style.textdecoration="*expression*"

*expression*=*element*.style.textdecoration

**Remarks**

Values include:

- none (default)
- underline
- overline
- line-through
- blink

*VML Standard Attribute*

**Example**

The text will be underlined.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="text-decoration:underline;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml textborder attribute
`msdn-online-vml-textborder-attribute.md`

					

					

Belirtme çizgisinin metin kenarlı olup olmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* textborder=" *ifadesi* ">

              **Açıklamalar**

False belirtme çizgisi metin kenarlı olmaz. Varsayılan değer True .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml textboxrect attribute
`msdn-online-vml-textboxrect-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines one or more text boxes inside a shape. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* textboxrect=" *expression* ">

**Script Syntax**

*element* .textboxrect="*expression*"

*expression*=*element*.textboxrect

**Remarks**

A textbox is defined by one or more sets of numbers specifying (in order) the left, top, right, and bottom points of the rectangle. Multiple sets are delimited by a semicolon. The default value is the same dimension value as the containing rectangle. If more than one textbox is defined, the comma-delimited quadruple sets that define each textbox are separated by semicolons. Normally textboxes come in sets of 1, 2, 3, or 6 rectangles on a shape.

*VML Standard Attribute*

**Example**

A textbox of 95 units by 95 units is defined and placed 5 units inside the top left corner of the shape.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50">
   <v:path id= "mypath" v="m 1,1 l 1,200, 200,200, 200,1 x e"
   textboxrect="5 5 100 100"/>
   </v:shape>
```

---

## msdn online vml textpathok attribute
`msdn-online-vml-textpathok-attribute.md`

					

					

Metin yolunun görüntülenip görüntülenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* textpathok=" *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi*. textpathok= "*ifadesi*"

              *ifadesi*=*öğesi*. metin yolu

              **Açıklamalar**

False , yolun metin yolu olamaz. Varsayılan değer False ' dir. Bir yolda metin görüntülemek için bu özniteliğin True olarak ayarlanmış olması gerekir.

VML Standart Özniteliği

              **Örnek**

Şeklin bir metin yolu vardır. "Hello VML" metni, gülümseme şeklindeki bir eğri boyunca görüntülenir.

```
   <v:curve id="tc" style="position:relative"
   from="50px 100px" to="400px 100px"
   control1="200px 200px" control2="300px 200px">
   <v:stroke weight="1pt" color="blue"
   filltype="solid"/>
   <v:fill on="True" color="yellow" color2="green" type="gradient"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" id="mytp"
   style="font:normal normal normal 36pt Arial"
   fitpath="True" string="Hello VML"/>
   </v:curve>
```

---

## msdn online vml top attribute
`msdn-online-vml-top-attribute.md`

					

					

Sayfanın akışında şeklin üzerindeki öğeye göre konumunu tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="top: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style.top="*ifadesi*"

.style.top* ifade=*öğesi

              **Açıklamalar**

              **Top** özniteliği, stiller için standart HTML **Top** özniteliğine benzer.

Birimler üst öğeye eşlenebilir veya mutlak birimlerde olabilir. Bu öznitelik, satır içi bağlantılı şekiller için yazılamaz.

Değerler şunlardır:

| Değer | Açıklama | 
|---|---|
| Otomatik | Bir öğenin sayfanın akışındaki varsayılan konumu. | 
| birimler | Mutlak birim belirleyicisi (cm, mm, in, pt, pc veya px) veya göreli birim belirleyicisi (em veya ex) olan bir sayı. Birim belirtilmemişse piksel (piksel) varsayılır. | 
| Yüzde | Üst nesnenin yüksekliğinin yüzdesi olarak ifade edilen değer. | 

VML Standart Özniteliği

              **Ayrıca Bkz.**

              **Örnek**

Şeklin üst kenarı, sayfanın akışında kendisinden önce gelen nesnenin 5 piksel altındadır.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:5;left:1;width:20;height:20">
   </v:rect>
```
              [Üst Öznitelik Örneği](https://learn.microsoft.com/tr-tr/previous-versions/bb264098(v=vs.85)). (Microsoft Internet Explorer 5 veya üzerini gerektirir.)

---

## msdn online vml trim attribute
`msdn-online-vml-trim-attribute.md`

					

					

Metnin üstünde ve altında fazladan boşluk kaldırılıp kaldırılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="trim: *ifade* ">

              **Betik Sözdizimi**

              *öğesi* .style.trim="*ifadesi*"

.style.trim* ifade=*öğesi

              **Açıklamalar**

True ise, artanlar ve alt öğeler için ayrılmış alan kaldırılır. Varsayılan değer False değeridir.

VML Standart Özniteliği

              **Örnek**

Yukarıdaki ve altındaki fazladan alan kırpılır.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="trim:True;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml units
`msdn-online-vml-units.md`

					

					

Aşağıdaki CSS birimleri VML tarafından kullanılır.

Göreli uzunluk birimleri

Em

Öğenin yazı tipinin yüksekliği.

Ex

"x" harfinin yüksekliği.

Px

Piksel.

%

Yüzde.

Mutlak uzunluk birimleri

içinde

inç (1 inç = 2,54 santimetre).

santim

Santimetre.

Mm

Milimetre.

Pt

Noktalar (1 nokta = 1/72 inç).

kişisel bilgisayar

Pika (1 pika = 12 puan).

Basamaklı stil sayfası (CSS) özelliklerindeki ölçümler ve konumlar uzunluk birimleri kullanılarak yapılır. Internet Explorer iki tür uzunluk birimini destekler: göreli ve mutlak.

Göreli uzunluk birimi, başka bir uzunluk özelliğine göre bir uzunluk belirtir. Göreli uzunluk birimleri, monitörden yazıcıya gibi bir çıkış cihazından diğerine daha iyi ölçeklendirilir. Yüzdeler ve anahtar sözcükler benzer şekilde performans gösterir.

Mutlak uzunluk birimi, inç veya santimetre gibi mutlak bir ölçü belirtir. Çıkış cihazının fiziksel özellikleri bilindiğinde mutlak uzunluk birimleri kullanışlıdır.

## Diğer Ölçü Birimleri

EMU

DAÜ (İngilizce ölçüm birimi) en küçük kullanışlı ölçü birimidir ve VML tarafından dahili birim depolama için kullanılır. Bir noktada inç başına 914400 EMU ve 12700 EMU vardır. EMU'lar kesirli olamaz.

EMU'lar 32 bit imzalı tam sayılarla tanımlandığından, en fazla EMU sayısı 2348 inçtir (yaklaşık 59 metre veya 65 yard). Ölçümler her zaman ekran veya sayfa boyutundaki bir çıkış cihazına sığacağından, her zaman bu aralık içinde olur.

              **Açıları**

Açı ölçümleri aşağıdaki soneklerle tanımlanabilir.

Sonek

Fd

Kesirli dereceler.

hiç kimse

Derece

Deg

Derece

rad

Radyan

---

## msdn online vml userdrawn attribute
`msdn-online-vml-userdrawn-attribute.md`

					

					

Kullanıcının şekli asıl slayda ekleyip eklemediğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:userdrawn=" *ifadesi* ">

              **Açıklamalar**

Microsoft PowerPoint tarafından kullanılır. Varsayılan değer False .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml userhidden attribute
`msdn-online-vml-userhidden-attribute.md`

					

					

Bir betik bağlantı noktasının gizlenip gizlenmeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:userhidden=" *ifadesi* ">

              **Açıklamalar**

Varsayılan değer False ' dir. True , şekil başka şekilde görünür olsa bile betik tutturucuları gizli kalır.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şeklin betik bağlantısı gizlenir.

```
   <v:rect id=myrect fillcolor="red" userhidden="True"
   style="position:relative;top:1;left:1;width:20;height:20">
   </v:rect>
```

---

## msdn online vml v attribute
`msdn-online-vml-v-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the commands that make up a path. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* v=" *expression* ">

**Script Syntax**

*element* .v="*expression*"

*expression*=*element*.v

**Remarks**

Overrides the **Path** attribute of a shape. Coordinates can be fixed numbers, relative numbers, or references to formulas (by using the format of "@n" where n is a formula number; for example, "@2" refers to the second formula in the formula array).

*VML Standard Attribute*

**Example**

A rectangle is created using the **V** attribute. Note that a lowercase letter L (**lineto** command) is used after the first set of comma-delimited coordinates.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red"
   style="top:1;left:1;width:50;height:50">
   <v:path id= "myPath" v="m 1,1 l 1,200, 200,200, 200,1 x e"/>
   </v:shape>
```

---

## msdn online vml v rotate letters attribute
`msdn-online-vml-v-rotate-letters-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the letters of the text are rotated. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* style="v-rotate-letters: *expression* ">

**Script Syntax**

*element* .style.v-rotate-letters="*expression*"

*expression*=*element*.style.v-rotate-letters

**Remarks**

If **True**, the letters of the text are rotated 90 degrees. The default value is **False**.

*VML Standard Attribute*

**Example**

The letters are rotated 90 degrees.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-rotate-letters:True;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v same letter heights attribute
`msdn-online-vml-v-same-letter-heights-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether all letters will be the same height regardless of initial case. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* style="v-same-letter-heights: *expression* ">

**Script Syntax**

*element* .style.v-same-letter-heights="*expression*"

*expression*=*element*.style.v-same-letter-heights

**Remarks**

If **True**, the lowercase letters are stretched to the height of the uppercase letters. The default value is **False**.

*VML Standard Attribute*

**Example**

All letters will be the same height, regardless of case.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-same-letter-heights:True;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v text align attribute
`msdn-online-vml-v-text-align-attribute.md`

					

					

Metnin hizalamasını tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="v-text-align: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style.v-text-align="*ifadesi*"

.style.v-text-align* ifade=*öğesi

              **Açıklamalar**

Değerler şunlardır:

- sol (varsayılan)
- Sağ
- 
              **merkezi**
- 
              **iki yana yaslama**
- 
              **harf yaslama**
- 
              **esnetme iki yana yaslama**

VML Standart Özniteliği

              **Örnek**

Metin, yola sığacak şekilde genişletilir, ancak her harfin arasına fazladan boşluk konur.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-text-align:letter-justify;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v text anchor attribute
`msdn-online-vml-v-text-anchor-attribute.md`

					

					

Metin kutusundaki metnin dikey tutturma işlemini tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* v-text-anchor=" *ifadesi* ">

              **Açıklamalar**

Değerler şunlardır:

- üst (varsayılan)
- orta
- Alt
- 
              **üst orta**
- 
              **orta orta**
- Alt orta
- Üst taban çizgisi
- Alt taban çizgisi
- 
              **üst orta taban çizgisi**
- 
              **alt orta taban çizgisi**

Metin, öznitelik değeri tarafından gösterildiği gibi metin kutusunda dikey bir konuma sabitlenir. Metin tutturucunun hizalaması yalnızca MSO-Metne Sığdır **False**ise görünür. Bu öznitelik, ideografik diller için kullanılan **Vertical-Align** Style özniteliğinden farklıdır.

Bu öznitelik, Microsoft Office tarafından Web belgelerinde veri depolamak için kullanılır, ancak Microsoft Internet Explorer 5 veya daha büyük bir dosyada işlenmez.

VML Standart Özniteliği

              **Örnek**

Metin, metin kutusunun altına hizalanır.

```
   <v:shape id="rect01"
   coordorigin="0 0" coordsize="200 200"
   strokecolor="red" fillcolor="red"
   style="top:10pt;left:10pt;width:50pt;height:50pt"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:textbox style="v-text-anchor:bottom" id="mytextbox">
   VML
   </v:textbox/>
   </v:shape>
```

---

## msdn online vml v text kern attribute
`msdn-online-vml-v-text-kern-attribute.md`

					

					

Aralığın açık olup olmadığını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="v-text-kern: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style.v-text-kern="*ifadesi*"

.style.v-text-kern* ifade=*öğesi

              **Açıklamalar**

True , aralığı açılır. Varsayılan değer False ' dir. Aralık, düzensiz harf formlarını telafi etmek için belirli harf çiftleri arasındaki boşluğun kaldırılmasıdır. Örneğin, aralık açıksa büyük harf "T" ile küçük harf "i" arasındaki fazladan boşluk kaldırılır.

VML Standart Özniteliği

              **Örnek**

Aralık açık.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-text-kern:True;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v text reverse attribute
`msdn-online-vml-v-text-reverse-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether the layout order of rows is reversed. Read/write. **VgTriState**.

**Applies To**

**Tag Syntax**

<v: *element* style="v-text-reverse: *expression* ">

**Script Syntax**

*element* .style.v-text-reverse="*expression*"

*expression*=*element*.style.v-text-reverse

**Remarks**

If **True**, the layout order of rows is reversed. This attribute is used for vertical text layout. The default value is **False**.

*VML Standard Attribute*

**Example**

The layout order is reversed.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-text-reverse:True;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v text spacing attribute
`msdn-online-vml-v-text-spacing-attribute.md`

					

					

Metin için aralık miktarını tanımlar. Okuma/yazma. VgNumber .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="v-text-spacing: *ifade* ">

              **Betik Sözdizimi**

              *öğesi* .style.v-text-spacing="*ifadesi*"

.style.v-text-spacing* ifadesi=*öğesi

              **Açıklamalar**

Varsayılan değer 100'dür. Metin aralığı hakkında daha fazla bilgi için [V-Metin Aralığı Modu](msdn-online-vml-v-text-spacing-mode-attribute.html) özniteliğine bakın.

VML Standart Özniteliği

              **Örnek**

Her harf arasındaki harf aralığı 200 birim sıkılır.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-text-spacing:200;v-text-spacing-mode:tightening;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml v text spacing mode attribute
`msdn-online-vml-v-text-spacing-mode-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the mode for letterspacing. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="v-text-spacing-mode: *expression* ">

**Script Syntax**

*element* .style.v-text-spacing-mode="*expression*"

*expression*=*element*.style.v-text-spacing-mode

**Remarks**

Values include

- **tightening**(default)
- **tracking**

This attribute determines whether space will be removed between each letter (tightening) or added between each letter (tracking). The amount of letterspacing change is defined by the [V-Text-Spacing](msdn-online-vml-v-text-spacing-attribute.html) attribute.

*VML Standard Attribute*

**Example**

The letterspacing between each letter is increased by 200 units.

```
   <v:line from="50 100" to="400 100">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="v-text-spacing:200;v-text-spacing-mode:tracking;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml vertices attribute
`msdn-online-vml-vertices-attribute.md`

					

					

Bir yolun köşelerinin düzenleyici tarafından değiştirilip değiştirilemeyeceğini belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <o: *öğesi* vertices=" *ifadesi* ">

              **Açıklamalar**

True bir yolun köşelerinin düzenleme noktaları kilitlenir. Varsayılan değer Microsoft Office Otomatik Şekilleri için True , aksi halde False .

Microsoft Office Uzantıları Özniteliği

---

## msdn online vml vgangleindegrees data type
`msdn-online-vml-vgangleindegrees-data-type.md`

					

					

Bir açıyı tanımlayan pozitif veya negatif sayı.

---

## msdn online vml vgblackwhitemode
`msdn-online-vml-vgblackwhitemode.md`

					

					

Siyah beyaz için işleme modu. Olası değerler şunlardır:

- 
              **Renk**
- Otomatik
- Gri Tonlamalı
- LightGrayScale
- 
              **InverseGray**
- 
              **GrayOutline**
- 
              **BlackTextAndLines**
- 
              **HighContrast**
- siyah
- beyaz
- 
              **Çizilmemiş**

---

## msdn online vml vgfraction data type
`msdn-online-vml-vgfraction-data-type.md`

					

					

0,0 ile 1,0 arasında değişen kayan nokta sayısı. Kesirler de yüzde olarak belirtilebilir; örneğin, "50%".

---

## msdn online vml vglength
`msdn-online-vml-vglength.md`

					

					

Ölçü uzunluğunu gösteren **Uzun** (32 bit) pozitif işaretli tamsayı. Bunun birim değeri bir *Emu* (İngilizce Ölçüm Birimi). Bir inçte 914.400 emus var.

---

## msdn online vml vgtristate
`msdn-online-vml-vgtristate.md`

					

					

Değerler şunlardır:

- 
              **True**
- 
              **False**
- karma

---

## msdn online vml viewpoint attribute
`msdn-online-vml-viewpoint-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the viewpoint of the observer. Read/write. **VgVector3D**.

**Applies To**

**Tag Syntax**

<o: *element* viewpoint=" *expression* ">

**Script Syntax**

*element* .viewpoint="*expression*"

*expression*=*element*.viewpoint

**Remarks**

The default is 0,0,0.

*Microsoft Office Extensions Attribute*

---

## msdn online vml viewpointorigin attribute
`msdn-online-vml-viewpointorigin-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the origin of the viewpoint within the bounding box of the shape. Read/write. **VgVector2D**.

**Applies To**

**Tag Syntax**

<o: *element* viewpointorigin=" *expression* ">

**Script Syntax**

*element* .viewpointorigin="*expression*"

*expression*=*element*.viewpointorigin

**Remarks**

Defines the viewpoint in terms of the x and y values of the original shape. The x and y values range from 0.5 to -0.5 (50% to -50% of the shape's coordinate origin). The default is 0,0.

*Microsoft Office Extensions Attribute*

---

## msdn online vml visibility attribute
`msdn-online-vml-visibility-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines whether a shape is displayed. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="visibility: *expression* ">

**Script Syntax**

*element* .style.visibility="*expression*"

*expression*=*element*.style.visibility

**Remarks**

The **Visibility** attribute is similar to the standard HTML **Visibility** attribute for styles.

Values include:

| Value | Description | 
|---|---|
| visible | The shape is visible. | 
| hidden | The shape is not visible, but is still part of the flow of the objects in the browser. Mouse events are not processed. | 
| inherit | Default. The visibility state is inherited from the parent of the shape. Microsoft Office applications only use inheritandhidden; any other values are mapped toinherit. | 
| collapse | Used for graphical editing applications that can collapse groups of shapes; for example, outliners. | 

*VML Standard Attribute*

**Example**

The following code creates a shape but makes it hidden. Other objects in the document will flow around it, leaving a space the same size as the shape.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:20;height:20;visibility:hidden">
   </v:rect>
```
[Visibility Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264100(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml weight attribute
`msdn-online-vml-weight-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the thickness of a stroke. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* weight=" *expression* ">

**Script Syntax**

*element* .weight="*expression*"

*expression*=*element*.weight

**Remarks**

This attribute is the same as the **StrokeWeight** attribute of **Shape** and overrides it. The default value is 1 point.

*VML Standard Attribute*

**Example**

The stroke has a thickness of 5 points, not 2 points.

```
   <v:shape id="rect01"
   strokecolor="red" fillcolor="red" strokeweight="2pt"
   style="top:20;left:20;width:30;height:30"
   path="m 1,1 l 1,200, 200,200, 200,1 x e">
   <v:stroke weight="5pt"/>
   </v:shape>
```

---

## msdn online vml width attribute
`msdn-online-vml-width-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Defines the width of the shape. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="width: *expression* ">

**Script Syntax**

*element* .style.width="*expression*"

*expression*=*element*.style.width

**Remarks**

The **Width** attribute is similar to the standard HTML **Width** attribute for styles.

Units may be mapped to the parent element or may be in absolute units.

Values include:

| Value | Description | 
|---|---|
| Auto | Default position of an element in the flow of the page. | 
| units | A number with an absolute units designator (cm, mm, in, pt, pc, or px) or a relative units designator (em or ex). If no units are given, pixels (px) is assumed. | 
| percentage | Value expressed as a percentage of the parent object's width. | 

*VML Standard Attribute*

**See Also**

**Example**

The width of the shape is 25.

```
   <v:rect id=myrect fillcolor="red"
   style="position:relative;top:1;left:1;width:25;height:20">
   </v:rect>
```
[Width Attribute Example](https://learn.microsoft.com/en-us/previous-versions/bb264101(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)

---

## msdn online vml wrapcoords attribute
`msdn-online-vml-wrapcoords-attribute.md`

					

					

Şekli çevreleyen sınırlayıcı çokgeni tanımlar. Okuma/yazma. dize .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* o:wrapcoords=" *ifadesi* ">

              **Açıklamalar**

Virgülle ayrılmış x ve ycoordinates listesini açıklar; yani, "x1,y1,x2,y2,x3,y3,..." Bu, metin bir şeklin çevresinde sıkı bir şekilde sarmalandığında kullanılır. 
              **MSO Kaydırma Modu** özniteliği sıkı  veya **aracılığıyla**olarak ayarlanana kadar varsayılan değer NULL **(boş bir dize)**.

Microsoft Office Uzantıları Özniteliği

              **Örnek**

Şekilde, yoldan 5 birim daha büyük bir metin kaydırma sınırlayıcı kutusu vardır.

```
   <v:shape id="rect01" WrapCoords="0,0 0,200, 200,200, 200,0"
   fillcolor="red" strokecolor="red"
   coordorigin="-500 -500" coordsize="1000 1000"
   style="position:relative;top:0;left:0;width:100pt;height:100pt;mso-wrap-distance-top:10pt"
   path="m 5,5 l 5,195, 195,195, 195,5 x e">
   </v:shape>
```

---

## msdn online vml xrange attribute
`msdn-online-vml-xrange-attribute.md`

					

					

Bir tanıtıcının thexrange öğesini tanımlar. VgVector2D okuma/yazma.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* xrange=" *ifadesi* ">

              **Açıklamalar**

Tutamaç için x yönünde bir minimum ve en yüksek değer tanımlanır. Her değer bir sabit veya formül olabilir. Bir değer tanımlanmamışsa tutamaç bu yönde sınır olmadan taşınabilir. Varsayılan değer 0,0'dır.

VML Standart Özniteliği

---

## msdn online vml xscale attribute
`msdn-online-vml-xscale-attribute.md`

					

					

Şekil yolu yerine düz metin yolunun kullanılıp kullanılmayacağını belirler. Okuma/yazma. VgTriState .

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* style="xscale: *ifadesi* ">

              **Betik Sözdizimi**

              *öğesi* .style.xscale="*ifadesi*"

.style.xscale* ifadesi=*öğesi

              **Açıklamalar**

True metin, şeklin alt sınırının x değeri boyunca soldan sağa doğru yol boyunca çalışır. Varsayılan değer False değeridir.

VML Standart Özniteliği

              **Örnek**

Metin, şekil yolu çapraz olsa bile yatay bir çizgi üzerinde çizilmiş gibi görünür.

```
   <v:line from="100 100" to="400 400">
   <v:fill on="True" color="red"/>
   <v:path textpathok="True"/>
   <v:textpath on="True" string="VML Text"
   style="xscale:true;font:normal normal normal 36pt Arial"/>
   </v:line>
```

---

## msdn online vml yrange attribute
`msdn-online-vml-yrange-attribute.md`

					

					

Bir tanıtıcının y aralığını tanımlar. Okuma/yazma. 
              **VgVector2D**.

              **
              ** için geçerlidir

etiket sözdizimi

              <v: *öğesi* yrange=" *ifadesi* ">

              **Açıklamalar**

Tutamaç için y yönünde bir en düşük ve en yüksek değer tanımlanır. Her değer bir sabit veya formül olabilir. Bir değer tanımlanmamışsa tutamaç bu yönde sınır olmadan taşınabilir. Varsayılan değer 0,0'dır.

VML Standart Özniteliği

---

## msdn online vml z index attribute
`msdn-online-vml-z-index-attribute.md`

					

					

This topic describes VML, a feature that is deprecated as of Windows Internet Explorer 9. Webpages and applications that rely on VML should be migrated to SVG or other widely supported standards.

Note

As of December 2011, this topic has been archived. As a result, it is no longer actively maintained. For more information, see [Archived Content](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/). For information, recommendations, and guidance regarding the current version of Windows Internet Explorer, see [Internet Explorer Developer Center](https://msdn.microsoft.com/ie/).

Determines the display order of overlapping shapes. Read/write. **String**.

**Applies To**

**Tag Syntax**

<v: *element* style="z-index: *expression* ">

**Script Syntax**

*element* .style.zindex="*expression*"

*expression*=*element*.style.zindex

**Remarks**

The **Z-Index** attribute is similar to the standard HTML **Z-Index** attribute for styles.

Values include:

| Value | Description | 
|---|---|
| Auto | The order that the shapes appear in the HTML page will be used, bottom to top. | 
| order | A number that represents the stacking precedence. A shape with a higher number will be displayed as if it wereoverlapping (in "front" of) a shape with a lower number. Negative numbers can be used. | 

*VML Standard Attribute*

**Example**

The red shape will be displayed in "front" of the blue shape, because it has a higher z-index.

```
   <v:rect id=bluerect fillcolor="blue"
   style="position:relative;top:1;left:1;width:20;height:20;z-index:1">
   </v:rect>
   <v:rect id=redrect fillcolor="red"
   style="position:relative;top:10;left:10;width:20;height:20;z-index:2">
   </v:rect>
```
[Z-Index Attribute Example](https://learn.microsoft.com/en-us/previous-versions/ms530275(v=vs.85)). (Requires Microsoft Internet Explorer 5 or greater.)
