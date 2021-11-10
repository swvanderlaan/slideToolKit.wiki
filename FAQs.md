## Everything you always wanted to know, and where afraid to ask.

Below we will collect all frequently ask questions and provide answers. We will also collect tips and tricks that will help you in applying `slideToolKit`. 


## Tips


## FAQs

### Should I save all the intermediate files and images?

Good question, ambivalent answer. By far the `slide2Tiles` process takes the longest in the context of `slideQuantify`. In the event you think it is likely you will rerun `CellProfiler` analyses it is recommended to keep the tiled images. A downside might be the use of space. 

The reason for `slide2Tiles` to take such a long time is also partly related to the magnification that is used, by default this is set at 20x in `slideQuantify`. You can also run the `slideToolKit` step-by-step providing more control, for instance you can use `--layer` in `slide2Tiles` to select the specific magnification. 

That said, we are working on improving `slide2Tiles` by re-designing it to a python-script which should speed up the work. 


> Below just placeholder text

### Paragraph 1

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ante lacus, efficitur sit amet urna nec, aliquam mattis velit. Nullam pellentesque, ipsum sit amet malesuada facilisis, orci diam blandit augue, eget malesuada odio ipsum ac nunc. Phasellus imperdiet ligula arcu, et cursus sapien vestibulum pharetra. Morbi ultrices pellentesque mi, nec cursus risus mattis vel. Aenean pellentesque lectus eu dolor lobortis, a ultrices lorem placerat. Fusce turpis nunc, molestie dapibus risus auctor, ornare vestibulum libero. Praesent sed magna venenatis, tincidunt magna id, vestibulum ante. Proin maximus malesuada purus nec gravida. Donec condimentum lacus in faucibus gravida. Fusce venenatis volutpat semper. Fusce semper suscipit orci, et dignissim tortor accumsan vitae. Aenean quis ligula sed ante molestie ultrices. Donec id metus quis turpis condimentum auctor ac ut quam. Etiam pretium, diam in sagittis congue, orci turpis pharetra elit, eu interdum massa sem in eros. Nulla pretium, augue quis vehicula commodo, lorem orci aliquam neque, sed viverra ipsum purus ut justo.

### Paragraph 2

Sed iaculis magna tristique nibh congue, quis dapibus lorem tincidunt. Sed elementum ligula ut nibh ultrices semper. In in lectus eget turpis varius egestas nec sit amet sem. Integer vulputate lorem non lorem accumsan dignissim. Curabitur hendrerit convallis orci nec mollis. Donec commodo dui lorem, et suscipit enim porttitor sed. Phasellus et lectus a ex volutpat sodales. Aenean consequat, nisi vitae porta malesuada, nibh justo semper erat, vitae pharetra leo velit sit amet lectus. Integer ut leo in ipsum fringilla egestas. Phasellus dapibus, leo nec viverra ornare, massa nulla venenatis odio, quis facilisis mauris sapien sed lectus. Fusce turpis diam, lobortis sit amet vulputate vitae, suscipit ut sem. Sed ultricies ex ex, vel faucibus orci elementum vitae.

### Paragraph 3

Fusce quis risus tellus. Fusce finibus faucibus tortor, vitae sodales nisi. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Morbi ac eros eget nunc consectetur iaculis. Morbi semper, enim ut sagittis congue, lacus lectus placerat justo, sed porttitor ex arcu eget neque. Vestibulum blandit magna vitae orci rutrum vehicula. In hac habitasse platea dictumst. Nam vulputate neque mauris, quis tristique libero efficitur ac. Phasellus erat nunc, imperdiet nec augue ut, vehicula aliquet sapien. Nunc bibendum at elit vitae consectetur. Quisque eget bibendum nulla, vitae malesuada orci. Morbi dolor sapien, consectetur sit amet odio ut, venenatis lobortis erat.

#### Paragraph 3.1 

Mauris finibus placerat ex quis ornare. Maecenas elit nunc, gravida et neque vitae, posuere consectetur risus. Maecenas auctor maximus convallis. Proin scelerisque quis tortor ut laoreet. Praesent et ex blandit, rhoncus nisi sit amet, molestie nibh. Suspendisse hendrerit ligula in fringilla feugiat. Duis cursus, orci ut dignissim pharetra, felis ligula scelerisque lectus, vitae laoreet est orci et nisl.

#### Paragraph 3.2

Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Duis nulla lacus, pharetra quis dolor non, rhoncus lobortis ante. Sed fringilla ut mi eu pretium. Phasellus suscipit fringilla dignissim. Sed commodo condimentum orci non posuere. Donec placerat arcu eu accumsan dictum. Pellentesque ornare tincidunt rhoncus.