** Note: These are old release notes. For updated notes see [Milestones](https://github.com/SimonCropp/PropertyChanged/issues/milestones?state=closed) **

=== 1.25.0.0 (02 June 2012) ===

 * Fix signing for PCL
 * Fix nuget for WP7 Mango
 * Make equality checking faster
 * Make class hierarchy checking faster

=== 1.22.0.0 (18 May 2012) ===

 * Update Cecil
 
=== 1.21.0.0 (13 May 2012) ===

 * Move over to PCL
 * Fix issue with equality checking for array properties

=== 1.20.0.0 (09 Apr 2012) ===

 * Fix Generic class not notifying dependant properties

=== 1.19.0.0 (27 Mar 2012) ===

 * Fix a small issue with generics and On_PropertyName_Changed

=== 1.17.0.0 (23 Mar 2012) ===

 * Fix for On{PropertyName}Changed with generic types


== 1.16.0.0 (22 Mar 2012) ===

 * Fix issue with field mapping
 * Fix issue with return statements

== 1.15.0.0 (12 Mar 2012) ===

 * Add attribute to not call IsChanged

== 1.14.0.0 (12 Mar 2012) ===

 * Fix issue with Metro Style apps


== 1.13.0.0 (04 Mar 2012) ===

 * Fix issue with equality checking of structs

== 1.11.0.0 (26 Feb 2012) ===

 * Fix SqlGuids - System.AccessViolationException was unhandled
 * Fix Issue 5 Property dependency ignored inside Linq "Select" extension method

== 1.10.0.0 (18 Feb 2012) ===

 * Fix Attribute not being removed issue

== 1.9.0.0 (12 Feb 2012) ===

 * Fix  Issue 3 Inconsistent behavior with dependent properties and DoNotNotify Attribute

== 1.8.0.0 (04 Feb 2012) ===

 * Fix Issue 1 Detects wrong interface when in WinRT
 * Fix Issue 2 Event field is different type on WinRT