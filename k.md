
siendo esta la guia para mark down que deseo aplicar 0:08
Hey guys, this episode we're talking
0:09
about Rails 8.1's new markdown mimetype
0:12
and renderer and how it works and how to
0:14
use it in your Rails apps. So I've got a
0:17
really simple Rails app here with a
0:19
scaffold for posts. They have a title,
0:21
they have a body. We're going to say
0:23
something like hello world and we're
0:25
going to use markdown here and say like
0:27
go rails httpsg goals.com
0:31
is awesome. Um and we'll write a little
0:34
markdown in there and we have this
0:37
rendered out but it's just a string.
0:38
Markdown is just text and we need to be
0:41
able to render this out in the UI with
0:44
proper HTML. Now, this new feature of
0:47
Rails 8.1 is not going to be for
0:50
rendering ht or markdown into HTML. It's
0:54
actually for rendering markdown as a
0:57
mime type and response type in your
1:00
views. So, in order to render this out
1:02
properly, we're going to use a gem
1:04
called common marker, which uh can take
1:07
basically your markdown text, convert it
1:09
to HTML, and render it out. So, I've
1:11
already got this gem installed, but you
1:13
can add it to your gem file and run
1:14
bundle to install it. And then we can
1:17
hop into our view and go to where the
1:20
post body is rendered. And we'll say
1:22
common marker to HTML. Give it that
1:26
content. And we can then mark it as HTML
1:30
safe afterwards. Now, there's a whole
1:32
bunch of options you can also add in
1:34
here as well, which you can check out
1:36
the common marker docs, but we're going
1:37
to use the defaults here. And we'll
1:39
refresh our page. And we now get go
1:41
rails is awesome. Go rails is the link
1:43
with the markdown and awesome is
1:46
italicized um because the markdown has
1:48
converted this over to an anchor tag and
1:52
an em tag. So that's awesome. That works
1:54
as we would expect it to. Now the Rails
1:57
8.1 feature of markdown as a mime type
2:00
and a renderer. It actually refers to
2:02
the renderer in your controllers. So
2:05
when you have a view like this where we
2:07
can respond to HTML or the JSON version
2:10
of this, we can now say format.m MD
2:13
that's going to look for the MD file
2:16
extension in the URL. Um and then we can
2:19
say render markdown which is the
2:22
markdown renderer. So this MD is the
2:25
mime type um and the shortcut for that.
2:27
Then we have render markdown and we can
2:30
give it the post and this if we try to
2:33
do this in the browser and visit 3.md
2:37
it's going to give us an internal server
2:39
error and it's going to be undefined
2:41
method call for an instance of post.
2:43
What's going on here is basically that
2:45
the markdown renderer will attempt to
2:48
call to markdown on our model and we can
2:52
then delegate this to the body attribute
2:55
where our markdown text is. And if we
2:57
refresh in our browser, we get the raw
2:59
markdown uh content as we would expect
3:02
here. And if we open the um network
3:05
browser and we refresh, we can see this
3:08
request and the content type is going to
3:10
be text/markdown
3:12
uh character set of UTF8. So that's the
3:15
mime type being rendered out um for the
3:18
content type of our response. And this
3:21
is something useful in the day of AI. As
3:24
uh DHH mentions, markdown is what we use
3:27
to give to our LLMs in order to read
3:32
this and use this as context in your
3:34
request. Um so this is super useful for
3:38
that, but it doesn't actually do
3:39
rendering of markdown to HTML. And
3:42
that's where something like common
3:44
marker is going to come into play. This
3:46
is what I've switched to using for
3:47
pretty much everything these days. It
3:49
has a bunch of options, lots of the same
3:52
GitHub flavored markdown features as
3:55
well and it works really great and
3:57
that's what we can use to actually
3:58
render it out as HTML in the browser.
4:01
But now we have the format MD mime type
4:06
registered as well as the markdown
4:07
renderer and all we have to do is define
4:10
that to markdown method and we are good
4:13
to go. So, we can have any of our views
4:16
now respond with markdown um as a
4:20
content type. So, that's pretty awesome.
4:21
Um that's really all there is to it.
4:23
This is not a big feature. I know a lot
4:25
of people were super excited about it. I
4:27
think a lot of people assumed it was
4:29
something like this common marker being
4:31
added to Rails, but it's not. It's
4:33
actually just the content type mime type
4:37
and the render renderer. Um and that's
4:40
the confusing part. But I think the
4:42
renderer uh just refers to having the
4:45
render helper understand that yes, this
4:47
mime type um should go and return this
4:51
content. Uh so that's all there is to it
4:54
really. There's not a whole bunch to
4:56
talk about here, but that is all you
4:58
need to do in your models in order to
5:01
make them render out as markdown. So
5:04
that's pretty awesome.








quiero que las tecnologias que sea tipo post 

y quiero debes pensar que a futuro quiero que mi base de datos sea algo así ActiveRecord::Schema[8.1].define(version: 2026_02_27_223841) do
  # These are extensions that must be enabled in order to support this database
  enable_extension "pg_catalog.plpgsql"

  create_table "action_text_rich_texts", force: :cascade do |t|
    t.text "body"
    t.datetime "created_at", null: false
    t.string "name", null: false
    t.bigint "record_id", null: false
    t.string "record_type", null: false
    t.datetime "updated_at", null: false
    t.index ["record_type", "record_id", "name"], name: "index_action_text_rich_texts_uniqueness", unique: true
  end

  create_table "active_storage_attachments", force: :cascade do |t|
    t.bigint "blob_id", null: false
    t.datetime "created_at", precision: nil, null: false
    t.string "name", null: false
    t.bigint "record_id", null: false
    t.string "record_type", null: false
    t.index ["blob_id"], name: "index_active_storage_attachments_on_blob_id"
    t.index ["record_type", "record_id", "name", "blob_id"], name: "index_active_storage_attachments_uniqueness", unique: true
  end

  create_table "active_storage_blobs", force: :cascade do |t|
    t.bigint "byte_size", null: false
    t.string "checksum", null: false
    t.string "content_type"
    t.datetime "created_at", precision: nil, null: false
    t.string "filename", null: false
    t.string "key", null: false
    t.text "metadata"
    t.string "service_name", null: false
    t.index ["key"], name: "index_active_storage_blobs_on_key", unique: true
  end

  create_table "active_storage_variant_records", force: :cascade do |t|
    t.bigint "blob_id", null: false
    t.string "variation_digest", null: false
    t.index ["blob_id", "variation_digest"], name: "index_active_storage_variant_records_uniqueness", unique: true
  end

  create_table "activities", force: :cascade do |t|
    t.datetime "created_at", precision: nil, null: false
    t.string "key"
    t.bigint "owner_id"
    t.string "owner_type"
    t.text "parameters"
    t.bigint "recipient_id"
    t.string "recipient_type"
    t.bigint "trackable_id"
    t.string "trackable_type"
    t.datetime "updated_at", precision: nil, null: false
    t.index ["owner_id", "owner_type"], name: "index_activities_on_owner_id_and_owner_type"
    t.index ["owner_type", "owner_id"], name: "index_activities_on_owner_type_and_owner_id"
    t.index ["recipient_id", "recipient_type"], name: "index_activities_on_recipient_id_and_recipient_type"
    t.index ["recipient_type", "recipient_id"], name: "index_activities_on_recipient_type_and_recipient_id"
    t.index ["trackable_id", "trackable_type"], name: "index_activities_on_trackable_id_and_trackable_type"
    t.index ["trackable_type", "trackable_id"], name: "index_activities_on_trackable_type_and_trackable_id"
  end

  create_table "chapters", force: :cascade do |t|
    t.bigint "course_id", null: false
    t.datetime "created_at", null: false
    t.integer "lessons_count", default: 0, null: false
    t.integer "row_order"
    t.string "slug"
    t.string "title"
    t.datetime "updated_at", null: false
    t.index ["course_id"], name: "index_chapters_on_course_id"
    t.index ["slug"], name: "index_chapters_on_slug", unique: true
  end

  create_table "comments", force: :cascade do |t|
    t.text "content"
    t.datetime "created_at", null: false
    t.bigint "lesson_id", null: false
    t.datetime "updated_at", null: false
    t.bigint "user_id"
    t.index ["lesson_id"], name: "index_comments_on_lesson_id"
    t.index ["user_id"], name: "index_comments_on_user_id"
  end

  create_table "course_tags", force: :cascade do |t|
    t.bigint "course_id", null: false
    t.bigint "tag_id", null: false
    t.index ["course_id"], name: "index_course_tags_on_course_id"
    t.index ["tag_id"], name: "index_course_tags_on_tag_id"
  end

  create_table "courses", force: :cascade do |t|
    t.boolean "approved", default: false
    t.float "average_rating", default: 0.0, null: false
    t.integer "chapters_count", default: 0, null: false
    t.datetime "created_at", null: false
    t.text "description"
    t.integer "enrollments_count", default: 0, null: false
    t.integer "income", default: 0, null: false
    t.string "language", default: "English", null: false
    t.integer "lessons_count", default: 0, null: false
    t.string "level", default: "All levels", null: false
    t.text "marketing_description"
    t.integer "price", default: 0, null: false
    t.boolean "published", default: false
    t.string "slug"
    t.string "stripe_price_id"
    t.string "stripe_product_id"
    t.string "title"
    t.datetime "updated_at", null: false
    t.bigint "user_id"
    t.index ["slug"], name: "index_courses_on_slug", unique: true
    t.index ["user_id"], name: "index_courses_on_user_id"
  end
 entiendes ? va a cecer por eso quuiero hacerlo bien desde un principio así que hazlo hasta donde te indique antes pero que me recomiendas? que pongo en el sidebar pongo las tecnologias o pongo mejor los post o pongo las tecnologias como por ejemplo rails y al entrar todas las de rails con una imagen o algo en cuadros y luego entrar a  ver el mark down en html en el post 





