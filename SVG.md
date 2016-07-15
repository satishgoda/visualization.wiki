## Specification
* https://www.w3.org/TR/SVG/intro.html
* https://www.w3.org/TR/SVG/coords.html
* http://www.w3.org/TR/SVG/interact.html

## Viewers
* http://xmlgraphics.apache.org/batik/tools/browser.html

## Tutorial
* https://www.w3.org/Graphics/SVG/IG/resources/svgprimer.html
* http://rvlasveld.github.io/blog/2013/07/02/creating-interactive-graphs-with-svg-part-1
* http://rvlasveld.github.io/blog/2013/07/12/creating-interactive-graphs-with-svg-part-2

## Notes
* http://www.schepers.cc/svg/blendups/embedding.html
* http://dh.obdurodon.org/svg-embedding.xhtml
* https://www.w3.org/TR/SVG/struct.html#GElement

## Gurus
* http://www.adobe.com/devnet/svg/articles/svg-jon-ferraiolo-interview.html

## Misc
* http://keith-wood.name/svg.html
* http://dmitrybaranovskiy.github.io/raphael
* http://snapsvg.io/docs
* http://srufaculty.sru.edu/david.dailey/svg/intro/svg_intro.htm
* http://tutorials.jenkov.com/svg/svg-and-css.html
* http://goinkscape.com/category/inkscape-tutorials/inkscape-snap-svg
* https://inkscape.org/en/learn/animation

## Code Examples

```python
dg = DiGraph()

dg.add_edge('a', 'b')
dg.add_edge('a', 'c')
dg.add_edge('c', 'd')
dg.add_edge('e', 'f')
dg.add_edge('f', 'a')
dg.add_edge('h', 'j')
dg.add_edge('h', 'k')
dg.add_edge('f', 'a')
dg.add_edge('g', 'h')
dg.add_edge('f', 'g')
dg.add_edge('i', 'c')
dg.add_edge('f', 'b')
dg.add_edge('l', 'k')

for key in dg.node:
    dg.node[key]['id'] = key

write_dot(dg, "F:\webkit.dot")
pdg = graph_from_dot_file("F:\webkit.dot")
pdg.write_svg("F:\webkit.svg")

##

class SVGWebView(QtWebKit.QWebView):
    def __init__(self, *args, **kwargs):
        super(SVGWebView, self).__init__(*args, **kwargs)

    def load(self, path):
        svgData = open(path).read()
        self.setHtml(svgData)
        
        wpage = self.page()
        wframe = wpage.mainFrame()
        wdocument = wframe.documentElement()
        svg = wdocument.findFirst('svg')

        for element in svg.findAll('g'):
            if element.attribute('class') == 'node':
                ellipse = element.findFirst('ellipse')
                ellipse.setAttribute('fill', 'white')
                ellipse.setAttribute('stroke-width', '1')
    
    def mousePressEvent(self, evt):
        wframe = self.page().mainFrame()
        element = wframe.hitTestContent(evt.pos()).element()

        print evt.pos(), element.tagName()

        if element.parent().attribute('class') == 'node':
            if element.attribute('fill') == 'white':
                element.setAttribute('fill', 'gray')
            else:
                element.setAttribute('fill', 'white')

        super(SVGWebView, self).mousePressEvent(evt)

##

svgview = SVGWebView()

svgview.setWindowFlags(QtCore.Qt.WindowStaysOnTopHint)
svgview.show()

svgview.load("F:\webkit.svg")
```