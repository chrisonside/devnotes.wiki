Getting bullets to behave - http://stackoverflow.com/questions/9163240/text-is-wrapping-under-bullet-in-css-list

.touchpoint__teaser {
    /* To style bullet point color */
    color: $brand-colour;
    /* And then the text */
    span {
        color: $colour-black;
    }
    ul {
        list-style:outside disc;
        margin-left: 20px;
    }

    li {
        margin-bottom: 10px;
    }
}