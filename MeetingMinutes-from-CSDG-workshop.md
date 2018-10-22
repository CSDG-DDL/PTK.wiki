MeetingMinutes from CSDG-workshop


# Focus areas:

DetailingGroupRules:
- SearchByName component fully implemented
- Search by min/max angle in detail is fully implemented

DetailingGroupNodePlaneRules
- The pipeline of adding delegates to create nodeplanes based on detailing groups is implemented
- Nodeplane normal by surface and align by element name is implemented
- Nodeplane by vector is implemented

BTL:
- Drill component is implemented. Might be some bugs, but we don't know of any
- Cut component is bug tested
- Tenon component is implmented and bug-tested
- Mortise component is imlemented but have bugs

Strucutral components
- Karamba analysis component, is now calculating the model and adding/sorting the results to the structural assembly
- Structural assembly has got now two extra dictionaries
   1) element - force
   2) element - utilization report
- Utilization check component is checking all of the elements according to the EC5, it is full-filing above dictionaries with data
- Utilization preview, should create color breps according to defined by user utilization level
- Utilization report, is creating xml report.

Next workshop(CSDG) is planned to be
November 4-5-6

Agenda then:
More BTL components
Element alignment 