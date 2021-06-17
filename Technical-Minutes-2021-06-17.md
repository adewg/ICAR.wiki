We still are discussing the release ...

Release issues
1) Erwin will close the feed issues since they are already in develop
2) Arjan has added instructions for releasing a new release on the WIKI
3) The POST issue is the only remaining issue

No issues on the single POST

Anton has made an alternative proposal with partially processed batches
- Thomas mentions that he would like to have warnings next to the errors
- The response should be an array and not a collections - it looks like everyone agrees upon this one
- Returning a subset instead of the complete resource, in fact fields are mandatory.
> - Arjan indicates an alternative by using references in case of the errors. This seems to complicate streaming solutions, so looks no option
- A consideration is the it is easier to create a proposal that supports and partail processed bastches and "all or nothing" batches when starting from a partial proposal

Conclusion: Anton and Thomas will discuss this further in a seperate meeting with Andrew


Other issues:
An extra issue was created :  https://github.com/adewg/ICAR/issues/220
In the milking-visits resource a boolean is defined whether a milking was completed or not.
It seems in the current ADIS exchange there is an extra field which indicates whether the milking result should be used in calcaluations by the RMO.
After some discussion it probably goes in the direction of an extra field in the milking-visit reource. VIT and NCDX will investigate how they are using it right now.

 