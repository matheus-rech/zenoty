sources = files (
    'zenoty.c'
)

add_global_arguments('-Wno-unused-result', language : 'c')

gtk = dependency ('gtk+-3.0')
deps = [ gtk ]

executable (meson.project_name(), sources, dependencies: deps, install: true)
