# Granular AI tagging of user-generated content
This is an accompanying document for the [Generative AI disclosure policy for user content](USER_CONTENT_AI_POLICY.md), describing how to use the detailed tagging options of the `AI_GeneratedContent` component.

As stated in the policy, detailed tagging is **FULLY OPTIONAL** and not required to comply with the policy. However, when it is used, it must fully cover the actual usage.

However, providing detailed information has a number of benefits:
- Content will be visible to more users
- More content will be considered for featuring
- Users will be able to better understand how the technology was actually used

## What happens without granular tagging?
When any granular tagging information is missing, user content filters will assume the highest level of usage for the given aspect of the content and filter it.

The default `AI_GeneratedContent` component applies a generic AI tag, which will **always be filtered** when the user has filtering enabled.

Additional detail can let the content through a user's filters if they indicate that they are fine with the given level of usage.

### Hierarchy percentage
The easiest way to provide more detail about usage is to indicate how much of the content's hierarchy is affected by the use of generative AI. You do not need to calculate this value manually. It will be done automatically when the item/world is saved.

To allow this percentage to be calculated, the following criteria must apply:
- Switch `TagScope` value from `Global` to `ChildHierarchy`
- Ensure the tag is present **on the roots** of all affected hierarchies
    - In other words, all content made with generative AI must always be **under** an `AI_GeneratedContent` component with this scope
    - You can place as many `AI_GeneratedContent` components in the hierarchy as you need. The better the AI content is separated, the more accurate the calculated percentage can be
    - This excludes any Resonite-managed hierarchies that you don't have control over
- There are no instances of `AI_GeneratedContent` with `TagScope` set to `Global` in the saved hierarchy

**RECOMMENDATION:** In practice, whenever you make an item using generative AI, we recommend putting the tag on its root for simplicity.

When saving content (items or worlds), Resonite will calculate the number of slots under `AI_GeneratedContent` components and outside them to compute the final ratio. Slots with no components present on them are ignored for this purpose.

The goal of this filter is to understand roughly how much content is made with generative AI. For example, a world made mostly without generative AI, with only a few AI-generated objects, will show that only a small percentage of the hierarchy is tagged, removing ambiguity on the level of use. We understand that the meaning of the exact percentage will vary with the content itself, so we will leave it to each user to set their own limits based on the content they want to experience.

When filtering content, this aspect takes the highest precedence and will allow content through if it's below the percentage set by the user, even if it would not pass other filters.

Importantly, this filter also works even if **no other detailed information is provided**, making this the easiest way to provide fine-grained filtering.

#### Ensuring correct hierarchy tagging
When your content uses a scoped AI tag as described above, it's important that **no AI-generated content exists outside of the tagged hierarchies**.

If we receive a report of AI-generated content outside of a tagged hierarchy, we may ask you to correct the tagging.

### Detailed AI usage
The next step in providing detailed information is to add details on the specific usage of generative AI. This is also fully optional, regardless of whether hierarchy percentage tagging was used or not.

During filtering, this information can let content through a filter, even if it would not pass the hierarchy percentage filter.

To provide detailed AI usage, do the following:
- On the `AI_GeneratedContent` component, add a new entry to the `UsageDetails` list
- (Optional) Fill out `ToolName` with the name of the tool(s) / model(s) used or other information you find relevant
- (Optional) Fill out `Description` with a verbal description of how the technology was used
- Correctly indicate usage for the specific use:
     - `Translation` - check if generative AI was used for translation
     - `LiveInteraction` - check if your content interfaces with generative AI functionality
     - Indicate the highest level of usage (see below) depending on the type of content:
        - `TextUsage` - user-readable text, **NOT** including translation
        - `ImageUsage` - image assets, textures, sprites
        - `AudioUsage` - audio assets such as sound effects, ambiance or music, **EXCLUDING** audio tracks in video assets
        - `VideoUsage` - video assets (with or without audio track)
        - `ModelUsage` - 3D models, point clouds, Gaussian splats and other analogous model assets
        - `SceneUsage` - Object / Scene hierarchy & structure, **EXCLUDING** usage necessary to simply represent other types, e.g., asset providers and ProtoFlux
        - `CodeUsage` - generated code, such as ProtoFlux, WASM and so on

You can add multiple instances of `UsageDetails` if you wish to separate the usage per each tool used. However, a single entry with aggregate information is also acceptable.

#### Highest level of usage
Indicating content usage is done in several levels, depending on how generative AI was used. These are defined as follows, in increasing level of use:

- **None** - No generative AI functionality was used for the content
- **Concepts** - sketches, concepts, or other materials were used as a basis for the content, but the final content itself was human-made
- **Modifications** - when pre-existing human-made content was partially modified with AI
- **Generation** - when the entire content is fully generated by AI

While tagging, you need to indicate the highest level of usage for any final piece of content present.

For example:
- If all image assets were made by you based on sketches generated by AI, the highest usage level is `Concepts`
- If you used AI to partially modify some of the image assets you made, the highest usage level is `Modifications`
- If you prompted AI to generate some of the image assets, the highest level is `Generation`
    - It does not matter what form the prompt took, whether it was text or other image assets
    - It does not matter if you modify the assets afterwards, as long as parts of the generated image remain

When filtering, users indicate which level of usage they want to allow through the filter.

For example, users with the filter `ImageUsage` set to `Modifications` will see content tagged with `None`, `Concepts` and `Modifications`, but not `Generation`.

In order to pass through the filter, all types of content must pass.

For example, users with the filter `AudioUsage` set to `Generation` and `ImageUsage` set to `Modifications` will **NOT** see content that has both `AudioUsage` and `ImageUsage` indicated as `Generation`.
