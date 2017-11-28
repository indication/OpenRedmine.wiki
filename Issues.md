
# Schema

<table>
<tr>
  <th colspan=5>tag</th>
  <th>Count</th>
  <th>Attributes</th>
  <th>Note</th>
  <th>Version</th>
  <th>OpenRedmine Support</th>
</tr>
<tr>
  <td colspan=5>issues</td>
  <td>1</td>
  <td>total_count,offset,limit</td>
  <td>Root tag, Attributes is introduced in 1.1.0</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td rowspan=26></td>
  <td colspan=4>issue</td>
  <td>0..*</td>
  <td>-</td>
  <td>A issue</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td rowspan=25></td>
  <td colspan=3>project</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>project</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>tracker</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>Tracker</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>status</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>Status</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>priority</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>Issue priority</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>author</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>User who creates the issue</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>assigned_to</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>User who assigned to the issue</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>category</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>Project category</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>fixed_version</td>
  <td>0..1</td>
  <td>id,name</td>
  <td>Version</td>
  <td>1.0</td>
</tr>
<tr>
  <td colspan=3>parent</td>
  <td>0..1</td>
  <td>id</td>
  <td>Parent issue</td>
  <td>1.1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>subject</td>
  <td>1</td>
  <td>(body)</td>
  <td>Issue subject</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>description</td>
  <td>1</td>
  <td>(body)</td>
  <td>Issue description</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>start_date</td>
  <td>1</td>
  <td>(body)</td>
  <td>Start date(Can be empty)</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>due_date</td>
  <td>1</td>
  <td>(body)</td>
  <td>Due date(Can be empty)</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>done_ratio</td>
  <td>1</td>
  <td>(body,0-100)</td>
  <td>Done ratio</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>is_private</td>
  <td>1</td>
  <td>(body,true/false)</td>
  <td>Is private issue</td>
  <td>2.6.0</td>
  <th>Partial</th>
</tr>
<tr>
  <td colspan=3>estimated_hours</td>
  <td>1</td>
  <td>(body)</td>
  <td>Estimated hours</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>created_on</td>
  <td>1</td>
  <td>(body)</td>
  <td>Issue created date</td>
  <td>1.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>updated_on</td>
  <td>1</td>
  <td>(body)</td>
  <td>Issue modified date</td>
  <td>1.0</td>
  <th>Yes</th>
</tr><tr>
  <td colspan=3>closed_on</td>
  <td>1</td>
  <td>(body)</td>
  <td>Issue closed date</td>
  <td>2.3.0</td>
  <th>Yes</th>
</tr>
<tr>
  <td colspan=3>custom_fields</td>
  <td>0..1</td>
  <td>tag</td>
  <td>Coustom fields</td>
  <td>1.0</td>
  <th>No</th>
</tr>
<tr>
  <td></td>
  <td colspan=2>custom_field</td>
  <td>0..*</td>
  <td>id,name,(body)</td>
  <td>Coustom field</td>
  <td>1.0</td>
  <th>No</th>
</tr>

<tr>
  <td colspan=3>attachments</td>
  <td>0..1</td>
  <td>tag</td>
  <td>include=attachments to visible</td>
  <td>3.4.0</td>
  <th>Partial</th>
</tr>
<tr>
  <td></td>
  <td colspan=2>attachment</td>
  <td>0..*</td>
  <td></td>
  <td>attachment (TODO)</td>
  <td>3.4.0</td>
  <th>Partial</th>
</tr>
<tr>
  <td colspan=3>relations</td>
  <td>0..1</td>
  <td>tag</td>
  <td>include=relations to visible</td>
  <td>1.3.0</td>
  <th>Partial</th>
</tr>
<tr>
  <td></td>
  <td colspan=2>relation</td>
  <td>0..*</td>
  <td>id,issue_id,issue_to_id,<br />relation_type,delay</td>
  <td>relation</td>
  <td>1.3.0</td>
  <th>Partial</th>
</tr>
</table>

# Request URI

`/issues.xml`

# Parameters

TODO