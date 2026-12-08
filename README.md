# Conveyor Parcel Annotation and Tracking

I manually annotated **50 synthetic conveyor images** and tracked **two parcels across an eight-second, 96-frame clip** in CVAT. The two labels were `carton` and `poly_mailer`. This independent project uses original synthetic practice media.

## Tracking demonstration

![Animated view of two CVAT parcel tracks moving behind a scanner](tracking-demo.gif)

The animation uses the final CVAT export. Each parcel keeps its track ID as it passes behind the scanner. Dashed boxes indicate partial occlusion.

## Image annotation example

![A partially occluded carton and a fully visible blue mailer with bounding boxes](detection-example.jpg)

I boxed the visible portion of the brown carton and marked it **Occluded** because the scanner blocked part of it. The fully visible blue mailer received a separate box. I left parcels outside the image or below the project’s roughly 14-pixel visibility cutoff unannotated.

## Quality review

| Check | Final result |
| --- | --- |
| Still images | 50 reviewed, including empty scenes |
| Detection boxes | 87 of 87 reference boxes matched |
| Video tracking | 141 of 141 expected visible box positions matched across two tracks |
| Occlusion | 0 incorrect flags in the final detection and tracking exports |

The audit compared the final annotations with reference boxes using intersection over union of at least **0.75**. The first video audit found that the mailer box stayed too narrow between frames 19 and 46. I resized it at additional keyframes, corrected the occlusion flags where it entered the scanner, and re-exported the job for a second check.

## Annotation evidence

- [Detection annotations](detection-annotations.xml)
- [Tracking annotations](tracking-annotations.xml)

The XML files contain the annotation records from the final CVAT exports. The previews above render those same boxes on the synthetic media.

