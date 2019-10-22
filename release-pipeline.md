![release trigger](https://github.com/nikkh/maug3010/blob/master/images/release-trigger.jpg)

The release pipeline includes a single artifact called drop.  This is the output of the build pipeline. A continuous deployment trigger is set on the artifact which means that each time a new artifact appears, it will trigger a new instance of the release pipeline.

![release pipeline](https://github.com/nikkh/maug3010/blob/master/images/release-pipeline.jpg)